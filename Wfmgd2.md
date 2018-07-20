<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Wfmgd2"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

</div>

<table id="wikimid" width="100%" cellspacing="0" cellpadding="0">

<tbody>

<tr>

<td id="wikileft" valign="top">

*   [HomePage](../Main.1.html)
*   [WikiSandbox](WikiSandbox.html)

[PmWiki](../PmWiki.1.html)

*   [Initial Setup Tasks](../PmWiki/InitialSetupTasks.html)
*   [Basic Editing](../PmWiki/BasicEditing.html)
*   [Documentation Index](../PmWiki/DocumentationIndex.html)
*   [PmWiki FAQ](../PmWiki/FAQ.html)
*   [PmWikiPhilosophy](../PmWiki/PmWikiPhilosophy.html)
*   [Release Notes](../PmWiki/ReleaseNotes.html)
*   [ChangeLog](../PmWiki/ChangeLog.html)

Administration

*   [Access Instructions](../Help/Access.html)
*   [Account Management](../SiteAdmin/AuthUser%3Faction=edit.html)
*   [Adding images](../Help/AddImage.html)
*   [Optional Changes](../Help/Changes.html)

<span style="font-size:83%">[edit SideBar](../Site/SideBar%3Faction=edit.html)</span>

</td>

<td id="wikibody" valign="top">

<div id="wikicmds">

*   [View](Wfmgd2.html)
*   [Edit](Wfmgd2%3Faction=edit.html)
*   [History](Wfmgd2%3Faction=diff.html)
*   [Print](Wfmgd2%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Wfmgd2

</div>

<div id="wikitext">

<pre class="brush: plain">/*
 * Name: wfmgd2.c
 * Version: 0.1
 * Author: Haijun Zhu
 * Date: 2-11-2010
 * Description: Master daemon for running programs on the HPC.
 * 		  This program implements a daemon which waits for incoming requests from actors and fulfills them by 
 *		running their shell commands on the HPC.
 *		  An interesting requirement of this program is that it must be blocked waiting for two different kinds 
 *		of asynchronous events: messages from a named pipe, and signals sent by child processes which finished 
 *		running commands or system administrator who wants it to terminate. select isn't applicable in this 
 *		circumstance because this system call only handles blocking file descriptors.
 *		  We have several other solutions:
 *		  1) Simply block reading the named pipe. When a signal comes and the signal handler is called and returns, 
 *		the read system call returns -1 with errno set to EINTR. If we get such an errno, we check which signal 
 *		is sent to us, do some processing accordingly, and block reading the named pipe again. This solution is 
 *		the simplest one, however it doesn't work. If a signal is delivered after this program returns from reading 
 *		when interrupted by a signal and before it finishes processing it and blocks reading again, there is no 
 *		promising way to detect it (If we block all interested signals in the signal handler and unblock them 
 *		after we finish signal processing and are going back to block reading again, a window between unblocking 
 *		signals and blocking reading exists. If a signal is delivered in this window, it is lost). The only surefire 
 *		solution is block all interested signals first, then ATOMICALLY unblock them and block reading the named pipe. 
 *		sigsuspend is able to do this, however only for sleeping (that is, we can atomically wait for signals if we 
 *		are blocked to do nothing. Unfortunately, we must be blocked reading the named pipe).
 *		
 *      3-24-2010: It seems pselect can do this.
 *
 *		  2) Use threads. A thread is dedicated to signal processing, while all other threads are blocked from all 
 *		signals. This way, one thread of the program can be blocked reading the named pipe and the whole program can 
 *		be blocked waiting for signals and reading the named pipe simultaneously without interfering with each other. 
 *		This is an elegant solution and is adopted here. The price to pay for this solution is, we must deal with
 *		thread synchronization carefully.
 *		  3) Use asynchronous IO. File descriptor of the named pipe is set asynchronous and SIGIO will be delivered 
 *		when the named pipe is readable. sigsuspend can be used now because we only needs to be blocked waiting for 
 *		signals. However, AIO support is different on different platforms. Especially, on BSD based systems asynchronous 
 *		IO is only supported for terminal and network devices (Linux supports AIO since 2.6).
 *
 *		3-25-2010: Named pipe is used in this implementation, but message queue, UNIX domain socket can also do the 
 *				   job (UDS might be a better choice than named pipe because it supports unique connection between 
 *				   client and server automatically).
 *      3-26-2010: Another way to structure this program is move the daemon to the server side and let the client program
 *                 communicate with the daemon by sockets. This solution is not quite scalable if we are to use more 
 *				   servers and other means of high performance computing.
 *
 */
#include <syslog.h>
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <signal.h>
#include <pthread.h>
#include <sys/stat.h>
#include <limits.h>
#include <getopt.h>
#include <arpa/inet.h>

#include "libpq-fe.h"
#include "wf.h"
#include "list2.h"

/* Data structure for running and pending programs. */
typedef struct _prog
{
	struct list_head     lh;
	pid_t                ssh_pid;             /* pid of the ssh process running the command */
	long                 wf_id;               /* id of the workflow that contains the actor */
    int                  ncpu;                /* number of CPUs needed to run the command */
	int                  status;              /* status of the program: pending, running, etc */
	int                  destroy_after_use;   /* destroy this structure after use */
	char                *client_pipe;         /* pipe used to communicate with the client */
	char                *actor_name;          /* name of the actor to run */
	char                *working_dir;         /* root working directory on HPC for this program */
    char                *cmd;                 /* command to be executed */
} prog;

/* Data structure for database task to be run by database accessing thread sequentially. */
typedef struct _db_task
{
	struct list_head  lh;
	int               finished;
	int               sync;                   /* if set, the thread which submits this task will
	                                           * wait until the task is finished. */
    int               must_run;               /* if set, this task must be run if it is still in 
	                                           * the list when the program is exiting. Be sure 
											   * memory accessed by such tasks must be allocated
						     		           * dynamically because when they are running the 
								               * thread that created them may no longer exist.
	                                           */
	void            (*fn)(void* , void**);    /* function to be executed in this task */
	void             *param;                  /* parameter passed to the function to be executed. */
	void            **result;                 /* memory for storing result */
} db_task;

static void  make_daemon(const char*);
static prog *prog_init();
static void  prog_destroy(prog*);
static void *sig_thr_fn(void*);
static void *db_thr_fn(void*);
static void *exit_thr_fn(void*);
static void  run_task(void(*)(void* , void**) , void* , void** , int , int);
static void  do_message(const char*);
static void  stop_program(const char*);
static void  start_program(const char* , const char* , const char*);
static void  exit_nicely(int);
static int  _cleanup();
static void  do_sig_chld();
static void  db_find_actor(void* , void**);
static void  db_update_actor_status(void* , void**);
static void  db_run_sql_update(void* , void**);
static int   notify_client(const char*, char);
static int   run_prog_with_ssh(prog* , int);
static void  sig_chld_handler(int);

/* Stuff that should be restored when forking a child. */
static mode_t           old_mask;
static sigset_t         old_sig_set;
static struct sigaction old_sig_chld_act;

static PGconn *conn;
static pthread_t main_tid , sig_tid , db_tid;

/* Signals we are interested in. Signals not in this set are always blocked. */
static sigset_t waiting_sig; 

/* Buffer for incoming request message. */
static char in_message_buf[PIPE_BUF+1];

/* File descriptor of the listening well-known named pipe. */
static int master_fd;

/* 
 * Flag set when the program is about to exit. A lock is used to make sure only one thread 
 * will be working on terminating the whole program.
 */
static int exit_flag = 0;
static pthread_mutex_t exit_lock = PTHREAD_MUTEX_INITIALIZER;

/* 
 * Flag, conditional variable, and lock used to wait for the main thread to exit. It is 
 * quite weird that the main thread can't be joined, so I have to use these stuff to make 
 * sure main thread has called pthread_exit. 
 */
static int main_exit_flag = 0;
static pthread_cond_t main_exit_ready = PTHREAD_COND_INITIALIZER;
static pthread_mutex_t main_exit_lock = PTHREAD_MUTEX_INITIALIZER;

/* Number of CPUs available in the HPC. */
static int num_available_cpus = NCPU;
static pthread_mutex_t avail_cpu_lock = PTHREAD_MUTEX_INITIALIZER;

/* List for pending and running programs. */
static LIST_HEAD(pending_prog_list);
static LIST_HEAD(running_prog_list);
/* 
 * Locks for protecting the two program lists. These lists are accessed from main thread and 
 * signal processing thread, thus protection is necessary.
 * Detour: It seems that one list might also suffice.
 * Important: deadlock prevention policy. In this program no more than two locks will be 
 * hold in the same time and when two locks are being hold, one of them must be a prog list 
 * lock. Therefore, our deadlock prevention policy is: ALWAYS get the prog list lock first
 * when two locks are required.
 */
static pthread_mutex_t pending_prog_lock = PTHREAD_MUTEX_INITIALIZER;
static pthread_mutex_t running_prog_lock = PTHREAD_MUTEX_INITIALIZER;

/* Database task list. */
static LIST_HEAD(db_task_list);
static pthread_cond_t db_task_ready = PTHREAD_COND_INITIALIZER;
static pthread_mutex_t db_task_lock = PTHREAD_MUTEX_INITIALIZER;

/* 
 * Used when waiting for db tasks to be finished. Only ONE such conditional variable is 
 * needed (not one for each task) because tasks are run sequentially. 
 */
static pthread_cond_t db_result_ready = PTHREAD_COND_INITIALIZER;
static pthread_mutex_t db_result_lock = PTHREAD_MUTEX_INITIALIZER;

int
main(int argc , char *argv[])
{
    int              n , fd; 
	char             buf[16];
	char            *cmd;
	sigset_t		 all_mask; 
	struct sigaction sa;
	struct flock     fl;
	struct stat      master_stat;
	pthread_attr_t   attr;

	if(argc != 1) {
		fprintf(stderr , "No argument is needed.");
		exit(1);
	}   

	if( (cmd = strrchr(argv[0] , '/')) == NULL ) { 
	    cmd = argv[0];
	} else {
	    cmd++;
	} 

	/* 
	 * Parameter handling: since this is a daemon process, we accept long parameters including 
	 * start, stop and restart. Start will be the default, which means if this program is invoked 
	 * without any parameter, it tries to start a new instance. 
	 * Note: restart is now treated as start. In the future if we get some configuration file 
	 * for it we will let restart to read this file and start again. 
	 */
	/* TODO: handling long parameters. */

	/* Make me a daemon. */
	make_daemon(cmd);

	/* Prepare for parent-child synchronization using pipes. */
	TELL_WAIT();

	/* 
	 * See if there is already an instance running. We must try grabbing the lock after we become a 
	 * daemon, because when make_daemon is called several child processes are created and the parent 
	 * exits. If we obtain the lock before calling make_daemon the lock will be lost in the child 
	 * process.
	 * Note: Don't specify O_TRUNC or O_EXCL. These two flags may modify the content of the lock file, 
	 * which should be carried out only AFTER we get the write lock of the entire file. The correct 
	 * logic is, if this file exists, we open it. if it doesn't exist, we try to create it. Then, we 
	 * try to get an exclusive lock on it. If we fail, another instance of this program is running. If 
	 * we succeed, we are the only instance and we truncate the file and write our pid into it.
	 */
	if( (fd = open(LOCKFILE , O_RDWR|O_CREAT , LOCKMODE)) == -1 ) { 
		syslog(LOG_ERR , "Can't open or create lockfile %s.pid." , cmd);
		exit(1);
	} else {
		/* Try grab a write lock on the whole file and write our pid into it */
		fl.l_type   = F_WRLCK;
		fl.l_start  = 0;
		fl.l_whence = SEEK_SET;
		fl.l_len    = 0;

		if( fcntl(fd , F_SETLK , &fl) == -1 ) {
			if ( errno == EACCES || errno == EAGAIN )
				syslog(LOG_ERR , "Another instance of %s is already running." , cmd);
			else
				syslog(LOG_ERR , "Failed to grab a lock on the lockfile: %s" , cmd);
			exit(1);
		}

#ifdef DEBUG
syslog(LOG_ERR , "In main thread, write lock successfully grabbed.");
#endif

		ftruncate(fd , 0);
		sprintf(buf , "%ld" , (long)getpid());
		write(fd , buf , strlen(buf)+1);
	}

	sigfillset(&all_mask);
	sigemptyset(&waiting_sig);
	sigaddset(&waiting_sig , SIGTERM);
	sigaddset(&waiting_sig , SIGPIPE);
	sigaddset(&waiting_sig , SIGCHLD);

	/* Block all signals in the main thread and db thread. */
	if( pthread_sigmask(SIG_BLOCK , &all_mask , &old_sig_set) != 0 ) {
		syslog(LOG_ERR , "Can't block signals");
		exit(1);
	}

	/* 
	 * Install an empty signal handler for SIGCHLD. Although we do nothing in this signal 
	 * handler, we still need it because if we don't do this the default action for SIGCHLD 
	 * is ignored and the system will not generate SIGCHLD for us when status of a 
	 * child changes.
	 */
	sa.sa_handler = sig_chld_handler;
	sigemptyset(&sa.sa_mask);
	sa.sa_flags = 0;
	if( sigaction(SIGCHLD , &sa , &old_sig_chld_act) != 0 ) {
		syslog(LOG_ERR , "Can't install signal handler for SIGCHLD");
		exit(1);
	}

	/* 
	 * Set all three threads as joinable. It is not sure whether the default detach state 
	 * is joinable or detached so we explicitly set it.
	 * Note: It seems that there is no way to change attributes of the main thread after it 
	 * starts to run. And, calling pthread_join on the main thread causes problem, at least 
	 * in Mac. So when exiting the program pthread_exit is called in the main thread but 
	 * pthread_join is NOT called.
	 */
	if( pthread_attr_init(&attr) != 0 ||
	    pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_JOINABLE) != 0 ) {
		syslog(LOG_ERR , "Can't initialize thread attribute");
		exit(1);
	}

	/* Set up signal processing in one thread and database accessing in another thread. */
	if( pthread_create(&sig_tid , &attr , sig_thr_fn , NULL) != 0 ||
	    pthread_create(&db_tid , &attr , db_thr_fn , NULL) != 0 ) {
		syslog(LOG_ERR , "Can't create thread");
		exit(1);
	} else {
		pthread_attr_destroy(&attr);
	}

	main_tid = pthread_self();

	conn = PQconnectdb("user=postgres dbname=workflow_db");
	if( PQstatus(conn) != CONNECTION_OK ) {
		syslog(LOG_ERR , "Connection to database failed: %s" , PQerrorMessage(conn));
		PQfinish(conn);
		exit(1);
	}/* From this point on we have an active db connection. When exiting, we 
	    must take care of it (and prospective waiting named pipes) by calling 
		exit_nicely. */

	/* Open the well-known named pipe. */
	unlink(WFMGD_FIFO); /* Try delete it first. */
	if( mkfifo(WFMGD_FIFO , S_IRWXU) != 0 ) {
		syslog(LOG_ERR , "Can't create the well-known named pipe");
		exit_nicely(1);
	}
	if( chown(WFMGD_FIFO , getuid() , getgid()) != 0 ) {
		/* 
		 * This program is started set-user-id and we want the real user 
		 * who starts this program to own this pipe. 
		 */
		syslog(LOG_ERR , "Can't chown to the real user");
		exit_nicely(1);
	}
	/*
	 * The named pipe is opened read-write although we only read from it because if we open it as
	 * read-only, each time when the number of writers becomes 0 we will read an end-of-file from 
	 * the pipe. POSIX said the behavior of opening a named pipe read-write is undefined, but Mac
	 * (also Linux, Solaris) supports it. Another way to avoiding the end-of-file is to open the 
	 * pipe twice, once read-only and once write-only. Then set the read-only file descriptor 
	 * nonblock by fcntl.
	 */
	if( (master_fd = open(WFMGD_FIFO , O_RDWR)) == -1 ) {
		syslog(LOG_ERR , "Can't open the well-known named pipe");
		exit_nicely(1);
	}
	if( fstat(master_fd , &master_stat) != 0 ) {
		syslog(LOG_ERR , "fstat on the opened well-known named pipe failed");
		exit_nicely(1);
	}
	if( !S_ISFIFO(master_stat.st_mode) ) {
		syslog(LOG_ERR , "The well-known named pipe file isn't open as a pipe");
		exit_nicely(1);
	}

	/* 
	 * Main loop: read from the well-known named pipe. Since signals are processed in another 
	 * thread, we will never be interrupted here. Therefore, if we get an error return there is 
	 * no need to verify whether it is caused by a signal and restart. 
	 */
	while( (n = read(master_fd , in_message_buf , PIPE_BUF)) != -1 ) {
		if( n > 0 ) {	
			/* Null-terminate the incoming message. */
			in_message_buf[n] = '\0';

#ifdef DEBUG
syslog(LOG_ERR , "In main thread: a message is received: %s" , in_message_buf);
#endif

			if( strncmp(in_message_buf , "exit" , 4) == 0 ) {
			/* 
			 * If the message is exit, it might be that the main thread is required to terminate, 
			 * or a wrong message (or even a deliberately made malicious message if this little 
			 * secret has leaked) is sent. 
			 */
				if( exit_flag ) {
					close(master_fd);
					exit_nicely(0);
				} else { /* Log and then ignore it. */ 
					syslog(LOG_INFO , "Exit message received when exit flag isn't set");
					continue;
				}
			} else {
				do_message(in_message_buf);
			}
		}
	}

	/* Error in read. */
	syslog(LOG_ERR , "Error when reading from the well-known pipe");
	exit_nicely(1);

	/* Impossible to be here, but is required by the language. */
	pthread_exit((void*)127);
 }

/*
 * Make current process a daemon.
 */
static void
make_daemon(const char *cmd)
{
	int           i , fd0 , fd1 , fd2;
	pid_t         pid;
	struct rlimit rl;

	/* Clear file creation mask. */
	old_mask = umask(0);

	/* Get maximum number of file descriptors. */
	if( getrlimit(RLIMIT_NOFILE , &rl) < 0 ) {
		fprintf(stderr , "%s: can't get file limit" , cmd);
		exit(1);
	}

	/* Become a session leader to lose controlling terminal. */
	if( (pid = fork()) < 0 ) {
		fprintf(stderr , "%s: can't fork" , cmd);
		exit(1);
	} else if ( pid > 0 ) {
		exit(0);
	}

	setsid();

	/* Start system logging. */    
	openlog(cmd , LOG_CONS|LOG_NOWAIT|LOG_ODELAY , LOG_DAEMON);

	/* Change working directory to root. */
	if( chdir("/") < 0 ) {
		fprintf(stderr , "Can't change directory to root");
		exit(1);
	}

	/* Close all possibly opened file descriptors. */
	if( rl.rlim_max == RLIM_INFINITY )
		rl.rlim_max = 1024;
	for( i = 0 ; i < rl.rlim_max ; i++ )
		close(i);

	/* Attach file descriptors 0, 1, 2 to /dev/null. */
	fd0 = open("/dev/null" , O_RDWR);
	fd1 = dup(fd0);
	fd2 = dup(fd0);
	if( fd0 != 0 || fd1 != 1 || fd2 != 2 ) {
		syslog(LOG_ERR , "Unexpected file descriptor %d, %d, %d" , fd0 , fd1 , fd2);
		exit(1);
	}
}

static prog*
prog_init()
{
	prog *pp;

	if( (pp = calloc(1 , sizeof(prog))) == NULL )
		return NULL;

	pp->destroy_after_use = 0;
	return pp;
}

static void
prog_destroy(prog *pp)
{
	free(pp->client_pipe);
	free(pp->actor_name);
	free(pp->working_dir);
	free(pp->cmd);
	free(pp);
}

/*
 * Process the incoming message. There are three possibilities:
 * 1\. A normal message, which means a client wants to start running a program. In this case, 
 *    we record the exclusive named pipe that is used to communicate with the client, run the 
 *    program by ssh only if the correspondent actor can be found and is in the status of 
 *    not-started.
 * 2\. An abnormal message, which means a client will exit soon and it is no longer interested 
 *	  in running its already submitted program. Such message contains only an exclusive named 
 *    pipe. In this case, we first make sure this client exists and if it doesn't we just 
 *    ignore this message. In the affirmative case, we stop the program, delete the correspondent 
 *    prog structure from memory, and update the correspondent actor's status to stopped.
 * 3\. A message started with "exit". This should come from another thread which tries 
 *    to exit the whole program. If a malicious user sends us such a message, the program won't 
 *    exit because the exit_flag must be set to respond to this message.
 */
static void
do_message(const char* mg) 
{
	int i , len , sw , sa;

	char client_pipe[PIPE_BUF+1]; 
	char wf_id[PIPE_BUF]; 
	char actor_name[PIPE_BUF];

	len = strlen(mg);
	for(i = 0 ; i < len && mg[i] != ' ' ; i++)
		client_pipe[i] = mg[i];
	client_pipe[i] = '\0';

	if( i == len ) { /* Only a named pipe is sent. */
		stop_program(client_pipe);
	} else {
		for(sw = ++i ; i < len && mg[i] != ' ' ; i++)
			wf_id[i - sw] = mg[i];
		wf_id[i - sw] = '\0';

		for(sa = ++i ; i < len && mg[i] != ' ' ; i++)
			actor_name[i - sa] = mg[i];
		actor_name[i - sa] = '\0';

		if( strlen(client_pipe) == 0 || 
			strlen(wf_id) == 0 || 
			strlen(actor_name) == 0 ||
			i != len ) {
			syslog(LOG_ERR , "Bad request message: %s" , mg);
		} else {
			start_program(client_pipe , wf_id , actor_name);
		}
	}	
}

 /*
  * Stop a program which is associated with the given named pipe. If this named pipe doesn't 
  * exist, do nothing.
  */
 static void
 stop_program(const char *client_pipe)
 {

#ifdef DEBUG
syslog(LOG_ERR , "The program corresponding to pipe %s will be stopped" , client_pipe);
#endif

	prog *pp = NULL;

	/* 
	 * Search the pending and running prog list to see if we can find this program. 
	 * Note the pending list should be searched first in case another thread remove 
	 * this program from the pending list and add it to the running list between the
	 * two searches (the reverse direction is impossible).
	 */
	pthread_mutex_lock(&pending_prog_lock);
	list_for_each_entry(pp , &pending_prog_list , lh) {
		if( strcmp(pp->client_pipe , client_pipe) == 0 ) {

#ifdef DEBUG
syslog(LOG_ERR , 
	   "Try to stop a pending program with workflow id %ld, actor name %s and ssh pid %ld" , 
	   pp->wf_id ,
	   pp->actor_name ,
	   pp->ssh_pid);
#endif

			list_del(&pp->lh);
			pp->status = ACTOR_STOPPED;
			/* Two locks hold. Be careful to check DEADLOCK! */
			run_task(db_update_actor_status , 
					 pp ,
					 NULL ,
					 MUST_RUN_WHEN_EXIT , 
					 NO_SYNC);
			pthread_mutex_unlock(&pending_prog_lock);
			/* Make sure the client will quit. */
			notify_client(client_pipe , REQUEST_STOPPED);
			prog_destroy(pp);
			return;
		}
	}
	pthread_mutex_unlock(&pending_prog_lock);

	pthread_mutex_lock(&running_prog_lock);
	list_for_each_entry(pp , &running_prog_list , lh) {
		if( strcmp(pp->client_pipe , client_pipe) == 0 ) {
			/* 
			 * Killing the ssh client process will cause the program running on 
			 * the ssh server to exit and the signal thread to receive a SIGCHLD. 
			 * The signal thread will take care of other stuff, including removing this 
			 * program from the running program list and destroy it, updating the database, 
			 * and notifying the waiting client.
			 */
			kill(pp->ssh_pid , SIGTERM);
			pthread_mutex_unlock(&running_prog_lock);
			return;
		}
	}
	pthread_mutex_unlock(&running_prog_lock);

	/* 
	 * It is possible that we can't find the program in both lists. For example, when we
	 * are searching the pending prog list the program finishes its execution and is 
	 * removed from the running prog list in the signal thread. On the other hand, if a 
	 * faulty client sends us only a named pipe without letting us run its program first we
	 * will also encounter this problem.
	 */
	syslog(LOG_INFO , 
		   "Attempt to stop a program corresponding to client pipe %s, but failed to find it" ,
		   client_pipe);
}

/*
 * Start a program which runs the shell command corresponding to the given workflow 
 * and actor. Result of this program will be communicated via the given named pipe.
 */
static void
start_program(const char *client_pipe , 
			  const char *wf_id , 
			  const char *actor_name)
{
	prog *pp;
	int  *actor_found = NULL;

	if( (pp = prog_init()) == NULL || 
	    (pp->actor_name = malloc(strlen(actor_name) + 1)) == NULL ||
		(pp->client_pipe = malloc(strlen(client_pipe) + 1)) == NULL ) {
		syslog(LOG_ERR , "malloc failed when trying to start a program");
		exit_nicely(1);
	}

	pp->wf_id = atol(wf_id);
	strcpy(pp->actor_name , actor_name);
	strcpy(pp->client_pipe , client_pipe);

	run_task(db_find_actor , 
			 pp , 
			 (void**)&actor_found , 
			 CAN_CANCEL_WHEN_EXIT , 
			 SYNC);

	/* 
	 * To start a program, a database record in the actors table with the same workflow
	 * id and actor name must exist and its status must be ACTOR_NOT_STARTED.
	 */
	if( actor_found ) {
		if(pp->status != ACTOR_NOT_STARTED) {
			notify_client(client_pipe , REQUEST_ILLEGAL_ACTOR_STATUS);
			syslog(LOG_ERR , 
				   "Actor with workflow id %ld, name %s cannot be started " \
				   "because it is in a status other than not-started" ,
				   pp->wf_id , 
				   pp->actor_name);
			prog_destroy(pp);
		} else {
			/* Return value is ignored. We don't care if it is pending or running. */
			(void)run_prog_with_ssh(pp , 1);
		}
	} else {
		notify_client(client_pipe , REQUEST_ACTOR_NOT_FOUND);
		syslog(LOG_ERR , 
			   "Actor with workflow id %ld, name %s cannot be found, " \
			   "which is associated with client pipe %s" , 
			   pp->wf_id , 
			   pp->actor_name , 
			   pp->client_pipe);
		prog_destroy(pp);
	}
}

/*
 * Run a progam with SSH if enough cpus are available. Then, add this prog to an appropriate list. 
 * A nonnegative value is returned if a program is started, otherwise 0 is returned (This is 
 * not failure, it just means cpu resource is unavailable). add_to_tail should be nonzero if the prog 
 * that can't be run because of lacking available cpus must be added to the tail of the pending 
 * prog list, otherwise it will be added to the head of the pending prog list.
 *
 * This function might be called when users submit new request or some program ends and cpus 
 * are released. In the first case, a fresh prog structure is built and if available cpus are
 * not enough to run it, this prog structure is added to the tail of the pending prog list. In the
 * second case, a prog structure is deleted from the head of the pending prog list (if there is
 * any prog in this list). Then, if there are still not enough cpus to run it (for example, if we
 * have 1 available cpu, a terminated program released 1 cpu, but the first pending program needs
 * 3 cpus to run), it should be put back to the head of the pending prog list. In short, we have
 * implemented a simple round robin scheduling policy. If in the future more complex scheduling 
 * policy is needed, we may have to use more complex data structure, like a priority queue, to store 
 * the pending progs.
 */
static int
run_prog_with_ssh(prog *pp , int add_to_tail)
{
	pid_t            ssh_pid;
	int              has_enough_cpu = 1;
	char            *env_buf;
	char            *sh_cmd_buf;
	char            *env[2];

	pthread_mutex_lock(&avail_cpu_lock);
	if( pp->ncpu <= num_available_cpus ) {
		num_available_cpus -= pp->ncpu;

#ifdef DEBUG
syslog(LOG_ERR , 
	   "In run_prog_with_ssh: %d cpu(s) are allocated to the prog corresponding to workflow %ld and actor %s. " \
	   "Now the system has %d cpu(s) available" , 
		pp->ncpu , 
		pp->wf_id , 
	    pp->actor_name ,
		num_available_cpus);
#endif

	} else
		has_enough_cpu = 0;
	pthread_mutex_unlock(&avail_cpu_lock);

	if(has_enough_cpu) {
		/* 
		 * Environment variable WORKING_DIR must be set when sending command to the 
		 * SSH server. SSH doen't pass environment variables directly for the sake of
		 * security. Therefore, setting WORKING_DIR when calling execle ssh doesn't work 
		 * because ssh doens't do sh-like string substitution. We have several ways 
		 * to address this problem.
		 * 1\. There is an option SendEnv that sets environment variables on the SSH
		 *    server. I haven't tested it yet. It is worth trying. 
		 * 2\. Substitute each $WORKING_DIR in cmd by hand, then exec ssh with cmd as
		 *    the command parameter.
		 * 3\. Set the WORKING_DIR environment variable, then call exec sh -c ssh. That 
		 *    is, we let our shell run ssh for us. sh will do string substitution 
		 *    before running ssh, thus the command actually seen by the ssh server has no 
		 *    reference to any environment variables. This is the solution we are using
		 *    currently.
		 * Note: Here two -t options are used in ssh to force the ssh server to allocate a 
		 * pseudo terminal as the control terminal when starting a shell to run the 
		 * command (If we run ssh from an interactive shell, only one -t is needed. Because 
		 * we are a daemon and thus don't have a control terminal, multiple -t options are needed). 
		 * If not doing so, stopping the ssh process in the client side (where this program is 
		 * running) can't stop the program running on the SSH server. If a pseudo terminal is 
		 * allocated and the ssh process is stopped, the pseudo terminal dies and the program 
		 * running on the SSH server lost its control terminal, which causes a SIGHUP being sent 
		 * to it and usually (unless the program explicitly ignores or catches this signal and returns,
		 * something that a scientific program rarely does) terminates it.
		 */
		if( (sh_cmd_buf = alloca(strlen(pp->cmd) + 128)) == NULL ||      /* Allocate memory from the stack, */
			(env_buf = alloca(strlen(pp->working_dir) + 32)) == NULL ) { /* thus freeing it isn't needed. */
			 syslog(LOG_ERR , "alloca failed");
			 notify_client(pp->client_pipe , REQUEST_MASTER_QUIT);
			 exit_nicely(1); 
		}
		snprintf(sh_cmd_buf ,
				 strlen(pp->cmd) + 128 , 
				 "ssh -t -t -i /Users/Haijun/.ssh/id_rsa_hpc username@machinename \"%s\"" , 
				 pp->cmd);
		snprintf(env_buf , 
				 strlen(pp->working_dir) + 32 , 
				 "WORKING_DIR=%s" , 
				 pp->working_dir);
		env[0] = env_buf;
		env[1] = NULL;
		if( (ssh_pid = fork()) < 0 ) {
			syslog(LOG_ERR , "Can't fork");
			notify_client(pp->client_pipe , REQUEST_MASTER_QUIT);
			exit_nicely(1);
		} else if( ssh_pid == 0 ) { /* child */
			/* Let the parent run first. */
			WAIT_PARENT();

			/* Restore the old file creation mask, signal mask and signal handler for SIGCHLD. */
			umask(old_mask);
			if( pthread_sigmask(SIG_SETMASK , &old_sig_set , NULL) != 0 ) {
				syslog(LOG_ERR , "Can't restore signal mask in child process");
				_exit(127);
			}
			if( sigaction(SIGCHLD , &old_sig_chld_act , NULL) != 0 ) {
				syslog(LOG_ERR , "Can't restore signal action for SIGCHLD in child process");
				_exit(127);
			}

			/* 
			 * Change effective uid back to real uid since we are a set-user-id program. Now the child 
			 * holds the identity of the user who starts the master daemon (Therefore, DON'T start the 
			 * master daemon as root).
			 * Note: It is said bash will reset the effective user id to the real user id if they don't
			 * match, but we would like to do it here to make sure the cmd won't be run as root.
			 */
			setuid(getuid());

#ifdef DEBUG
syslog(LOG_ERR , 
	   "In child process %ld: the ssh command to be run is %s, it needs %d cpu(s) " \
	   "to run, its working directory is %s" ,
	   getpid() , 
	   sh_cmd_buf , 
	   pp->ncpu ,
	   pp->working_dir);
#endif

			execle("/bin/sh" , "sh" , "-c" , sh_cmd_buf , (char*)0 , env);
			/* 
			 * Error in exec. Use _exit so that file streams or other stuff in the parent process
			 * will not be flushed (although no standard file streams are used now).
			 */
			_exit(127);
		} else { /* parent */
			/* 
			 * We must update db in the parent process first and let the child run next. This is the 
			 * reason why we synchronize parent and child. Had we not done so, if the child finishes 
			 * quickly enough, the signal thread, upon receiving a SIGCHLD, would have issued another 
			 * db updating task and the program's status will be changed to finished or failed, then 
			 * back to running.
			 */
			pp->ssh_pid = ssh_pid;
			pp->status = ACTOR_RUNNING;
			pthread_mutex_lock(&running_prog_lock);
			list_add_tail(&pp->lh , &running_prog_list);
			run_task(db_update_actor_status , 
					 pp , 
					 NULL , 
					 MUST_RUN_WHEN_EXIT , 
					 NO_SYNC);
			pthread_mutex_unlock(&running_prog_lock);
			/* Let the child run. */
			TELL_CHILD(ssh_pid);
			return(1);
		}
	} else {
		pp->status = ACTOR_PENDING;
		pthread_mutex_lock(&pending_prog_lock);
		if(add_to_tail)
			list_add_tail(&pp->lh , &pending_prog_list);
		else
			list_add(&pp->lh , &pending_prog_list);

		/* 
		 * Updating db MUST be done with the pending_prog_lock still being hold. 
		 * Otherwise, if another program finishes and renders this program 
		 * runnable, another db updating task might be run from the signal 
		 * thread before this one, which causes a running program's status 
		 * being set to running, and then to pending. In other words, we MUST 
		 * guarantee the appropriate db updating order.
		 * Note: two locks are hold in the following call, so be careful to check 
		 * the possibility of DEADLOCK!
		 */
		run_task(db_update_actor_status , 
				 pp , 
				 NULL , 
				 CAN_CANCEL_WHEN_EXIT , 
				 NO_SYNC);
		pthread_mutex_unlock(&pending_prog_lock);

#ifdef DEBUG
syslog(LOG_ERR , 
	   "In run_prog_with_ssh: the program corresponding to workflow %ld and actor %s " \
	   "is put to the pending list" ,
	   pp->wf_id , 
	   pp->actor_name);
#endif

		return(0);
	}

	/* Shouldn't be able to reach here, but is required by the language. */
	return(-1);
}

/*
 * Write to the client named pipe the status of their request, thus effectively wakes up them. 
 * Any error, such as the client named pipe can't be open or the client doesn't exist any more, 
 * is ignored.
 */
static int
notify_client(const char* client_pipe , char status)
{
	int         client_pipe_fd;
	struct stat c_stat;

	/* 
	 * Open in nonblock and write-only mode. If the client didn't open its exclusive named pipe 
	 * or closed it prematurely we will not get blocked.
	 */
	if( (client_pipe_fd = open(client_pipe , O_WRONLY|O_NONBLOCK)) == -1 ) {
		if( errno == ENXIO ) /* The client didn't open its named pipe for reading. */
			syslog(LOG_ERR , 
				   "Client with named pipe %s is closed prematurely and the master daemon isn't notified" ,
				   client_pipe);
		return 0;
	}

	if( fstat(client_pipe_fd , &c_stat) == -1 || !S_ISFIFO(c_stat.st_mode))
		return 0;

	/*
	 * A SIGPIPE will be generated here if the client closes the reading end of the named pipe 
	 * between the open and this write. We just ignore it.
	 */
	write(client_pipe_fd , &status , sizeof(char));
	/* 
	 * The client will get notified only once, so close its named pipe fd (which causes the 
	 * next read on the opened named pipe in the client side return an end-of-file) doesn't hassle
	 * the client.
	 */
	close(client_pipe_fd);
	return 1;
}

/* 
 * Query an actor. param must be a prog pointer and results will be filled into 
 * it. result stores an flag indicating whether query returns a record. 
 */
static void 
db_find_actor(void *param , void **result)
{
	int         c_fnum , n_fnum , w_fnum , s_fnum;
	prog       *pp;
	PGresult   *res;
	char       *c_res = NULL , *n_res = NULL , *w_res = NULL , *s_res = NULL;
	char        sql[128];
	const char *paramValues[1];

	pp = (prog*)param;
	/* The actor name is treated as an out-of-line parameter. */
	sprintf(sql , 
			"SELECT * FROM actors WHERE workflow_id = %ld AND name = $1" , 
			pp->wf_id);
	paramValues[0] = pp->actor_name;

	res = PQexecParams(conn , sql , 1 , NULL , paramValues , NULL , NULL , 1);
	if( PQresultStatus(res) != PGRES_TUPLES_OK ) {
		syslog(LOG_ERR , "SELECT failed: %s" , PQerrorMessage(conn));
		PQclear(res);
		exit_nicely(1);
	}

	if( PQntuples(res) == 0 ) {
		*result = (void*)NULL; 
	} else {
		c_fnum = PQfnumber(res , "command");
		n_fnum = PQfnumber(res , "num_of_cpus_needed");
		w_fnum = PQfnumber(res , "working_dir");
		s_fnum = PQfnumber(res , "status");
		c_res = PQgetvalue(res , 0 , c_fnum);
		n_res = PQgetvalue(res , 0 , n_fnum);
		w_res = PQgetvalue(res , 0 , w_fnum);
		s_res = PQgetvalue(res , 0 , s_fnum);
		if( c_res == NULL || n_res == NULL || w_res == NULL || s_res == NULL ) {
			*result = (void*)NULL;
		} else {
			*result = (void*)1; /* Any non-null pointer is fine here. */
			if( (pp->cmd = malloc(strlen(c_res) + 1)) == NULL || 
			    (pp->working_dir = malloc(strlen(w_res) + 1)) == NULL ) {
				syslog(LOG_ERR , "malloc failed");
				PQclear(res);
				exit_nicely(1);
			}
			strcpy(pp->cmd , c_res);
			strcpy(pp->working_dir , w_res);
			pp->ncpu = ntohl(*((uint32_t*)n_res));
			pp->status = ntohl(*((uint32_t*)s_res));
		}
	}
	PQclear(res);
}

/*
 * Update the status of an actor. param must be a prog pointer. result is ignored, so 
 * usually a NULL pointer should be passed. 
 */
static void
db_update_actor_status(void *param , void **result)
{
	prog       *pp;
	char        sql[128];
	PGresult   *res;
	const char *paramValues[1];

	pp = (prog*)param;
	/* Only the actor name is treated as out-of-line parameter. */
	sprintf(sql , 
			"UPDATE actors SET status = %d WHERE workflow_id = %ld AND name = $1" , 
			pp->status , 
			pp->wf_id);
	paramValues[0] = pp->actor_name;

	res = PQexecParams(conn , sql , 1 , NULL , paramValues , NULL , NULL , 1);
	if( PQresultStatus(res) != PGRES_COMMAND_OK ) {
		syslog(LOG_ERR , "UPDATE failed: %s" , PQerrorMessage(conn));
		PQclear(res);
		exit_nicely(1);
	}
	PQclear(res);

	/* 
	 * If destroy_after_use is set, destroy the this prog structure. Basically, if the status of an actor 
	 * is updated to any status other than pending and running, there is no need to keep the corresponding 
	 * used prog structure in memory.
	 */
	if(pp->destroy_after_use) prog_destroy(pp);
}

/*
 * Submit a sql update command directly. param must be a char pointer of the sql update command. 
 * result is ignored.
 */
static void
db_run_sql_update(void *param , void **result)
{
	char     *sql = (char*)param;
	PGresult *res;

	res = PQexec(conn , sql);
	if( PQresultStatus(res) != PGRES_COMMAND_OK ) {
		syslog(LOG_ERR , "Update failed: %s" , PQerrorMessage(conn));
		PQclear(res);
		exit_nicely(1);
	}
	PQclear(res);
}

/*
 * Called by a thread when it wants to terminate the whole program. This function sets some exit 
 * flags, creates an exit thread, and call pthread_exit, which causes the calling thread to exit. 
 * The exit thread then calls pthread_join on all joinable threads and call exit to terminate the 
 * whole program.
 */
static void
exit_nicely(int status)
{
	pthread_t me_tid , exit_tid;

	me_tid = pthread_self();

	/* 
	 * If the main thread itself wants to exit, set the main_exit_flag. 
	 * 
	 * We must set a flag especially for the main thread (because we can't call
	 * pthread_join on main thread in Mac) and this design seems a little unnecessarily complicated. 
	 * So, why should we bother with the main thread? We can create another thread which is 
	 * responsible for what the main thread is doing (listening to the master named 
	 * pipe), and let the main thread call pthread_exit after it set 
	 * up all these working threads. Since all of them are created joinable,
	 * it is quite simpler when we want to exit elegantly: just create an exit 
	 * thread and let it call pthread_join on all working threads in an 
	 * appropriate, predefined order. Unfortunately, I didn't do this in the first place.
	 */
	if( me_tid == main_tid ) {
		pthread_mutex_lock(&main_exit_lock);
		main_exit_flag = 1;
		pthread_mutex_unlock(&main_exit_lock);
		/* 
		 * If the exit procedure is initiated by a thread other than the main thread, 
		 * it is now blocked waiting for the main thread to set this flag. 
		 */
		pthread_cond_signal(&main_exit_ready);

#ifdef DEBUG
syslog(LOG_ERR , "In exit_nicely: main thread is ready to exit");
#endif

	}

	/* Try to grab the exit lock and set the exit flag. */
	if( pthread_mutex_trylock(&exit_lock) != 0 ) {
		/* 
		 * Another thread is calling this function, so we just take care of 
		 * ourselves and that thread (or another thread that changed the value of 
		 * exit_flag) will do the job. 
		 */
		pthread_exit((void*)status);
	} else {
		/* Here we get the exit lock so it is safe to test and set the exit flag. */
		if( exit_flag != 0 ) { 
			/* Terminating already in progress by another thread. */
			pthread_mutex_unlock(&exit_lock);
			pthread_exit((void*)status);
		} else {
			exit_flag = 1;
			pthread_mutex_unlock(&exit_lock);
		}
	}

	/* 
	 * Waits for the main thread to call pthread_exit. This is needed to deal 
	 * with the weird behavior of main thread in Mac. If we can call pthread_join 
	 * on the main thread, it would have been treated the same way as other 
	 * threads and only two lines are needed and these two lines should be put 
	 * in the exit thread function.
	 */
	if( me_tid != main_tid ) {
		/* 
		 * Write to the master fd "exit" will cause the main thread to exit since 
		 * the exit flag is set now.
		 */
		write(master_fd , "exit" , 4);

		/* 
		 * Seems the main thread can't be joined in Mac? Otherwise our life
		 * will be a lot easier. This is weird (I have done a simple test 
		 * to let a thread join a main thread and get a bus error in Mac).
		 pthread_join(main_tid , &main_ret); */

		/*
		 * Wait for the main thread to finish its job, call this function, and 
		 * set the main_exit_flag. It may submit new db tasks before it notice 
		 * the exit message so we must handle the main thread first before other threads 
		 * can be killed.
		 */
		pthread_mutex_lock(&main_exit_lock);
		while(main_exit_flag == 0)
			pthread_cond_wait(&main_exit_ready , &main_exit_lock);
		pthread_mutex_unlock(&main_exit_lock);

#ifdef DEBUG
syslog(LOG_ERR , "In exit_nicely: main thread exited upon receiving the exit message");
#endif

	}

	/* Then create the exit thread to terminate all threads. */
	if(pthread_create(&exit_tid , NULL , exit_thr_fn , (void*)status) != 0) {
		/* 
		 * This is horrible, we can't create a new thread to do the cleanup. 
		 * Awkwardly, we have to call _cleanup directly and exit. 
		 */
		syslog(LOG_ERR , "Can't perform ordered clean up. System might be in an inconsistent state");
		_cleanup();
		exit(1);
	} else {

#ifdef DEBUG
syslog(LOG_ERR , "In exit_nicely: exit thread created, the calling thread is exiting now");
#endif

		/* The exit thread will do the cleanup. we just exit now. */
		pthread_exit((void*)status);
	}
}

/*
 * Function run by the exit thread. This function terminates the other three working threads, 
 * then terminates the whole program by calling exit.
 */
static void*
exit_thr_fn(void *arg)
{
	void *db_ret , *sig_ret;
	int cleanup_err;

#ifdef DEBUG
syslog(LOG_ERR , "In exit thread: entering exit thread");
#endif

	/* 
	 * Sending SIGTERM will cause the signal processing thread to exit.
	 *
	 * If the signal thread itself starts the termination procedure it should have
	 * already called exit_nicely (and might have already called pthread_exit) 
	 * and isn't blocked in sig_wait waiting for signals. So, sending SIGTERM to it
	 * will do no harm.
	 */
	pthread_kill(sig_tid , SIGTERM);
	pthread_join(sig_tid , &sig_ret);

#ifdef DEBUG
syslog(LOG_ERR , "In exit thread: signal thread exited and is joined");
#endif

	/* Waking up db thread. Since the exit flag is set, db thread will exit. */
	pthread_cond_signal(&db_task_ready);
	pthread_join(db_tid , &db_ret);

#ifdef DEBUG
syslog(LOG_ERR , "In exit thread: db thread exited and is joined");
#endif

	/* Now we are the only survivor. Do cleanup. */
	cleanup_err = _cleanup();

	/*
	 * We are the last thread, call exit so that the exit status can be fetched 
	 * by our parent (pthread_exit can't do this).
	 */
	exit( (int)arg != 0 || cleanup_err != 0 || (int)db_ret != 0 || (int)sig_ret != 0 ? 1 : 0 );
}

/*
 * Do necessary cleaup: shut down all waiting named pipes, execute all tasks 
 * still in the db task list, and close the db connection. Normally, this 
 * function should be called in the exit thread when all other threads had been 
 * terminated. The only exception is if we can't create an exit thread it will 
 * be called directly from exit_nicely. In the latter case, inconsistency due
 * to contention among thread might happen.
 * Note: this function reads all lists without grabbing the correspondent locks 
 * first. If called from inside the exit thread this is not a problem, because 
 * at that time the exit thread is the only alive thread. If called directly 
 * from exit_nicely some concurrent problems may occur, but we can't do better 
 * than this. We tried to do it cleanly in a separate exit thread, but the 
 * system failed to created this thread.
 */
static int
_cleanup()
{

#ifdef DEBUG
syslog(LOG_ERR , "In _cleanup: entering clean up function");
#endif

	struct sigaction sa;
	db_task         *task;
	prog            *pp;
	char             sql_update[128];

	/* Delete the master named pipe from disk. */
	unlink(WFMGD_FIFO);

	/* Execute all must_run tasks still in the db task list. */
	list_for_each_entry(task , &db_task_list , lh) {
		if(task->must_run)
			(*task->fn)(task->param , task->result);
	}

	/* Shut down all waiting named pipes, including pending and running. */
	list_for_each_entry(pp , &pending_prog_list , lh) {
		notify_client(pp->client_pipe , REQUEST_MASTER_QUIT);
	}
	sprintf(sql_update , 
			"UPDATE actors SET status = %d WHERE status = %d" , 
			ACTOR_STOPPED ,
			ACTOR_PENDING);
	/* Run this db task directly because the db thread has already exited. */
	db_run_sql_update(sql_update , NULL);

	/* 
	 * Ignore SIGCHLD so that this signal will not be generated when we 
	 * kill the ssh processes that are waiting for the running programs.
	 */
	sa.sa_handler = SIG_IGN;
	sigemptyset(&sa.sa_mask);
	sa.sa_flags = 0;
	sigaction(SIGCHLD , &sa , NULL);
	list_for_each_entry(pp , &running_prog_list , lh) {
		notify_client(pp->client_pipe , REQUEST_MASTER_QUIT);
		kill(pp->ssh_pid , SIGTERM);
	}
	sprintf(sql_update ,
			"UPDATE actors SET status = %d WHERE status = %d" ,
			ACTOR_STOPPED ,
			ACTOR_RUNNING);
	db_run_sql_update(sql_update , NULL);

	/* Close the database connection. */
	PQfinish(conn);

#ifdef DEBUG
syslog(LOG_ERR , "In _cleanup: exiting clean up function");
#endif

	return 0;
}

/* 
 * An empty signal handler for SIGCHLD. Installed so that SIGCHLD will be generated by 
 * the system when status of a child has changed.
 */
static void
sig_chld_handler(int signo)
{ 
}

/*
 * Function run by the signal processing thread.
 */
static void*
sig_thr_fn(void *arg)
{
	int signo;

	while(1) {
		if( sigwait(&waiting_sig , &signo) == 0 ) {
			switch(signo) {
			case SIGTERM : 
				exit_nicely(0);
			case SIGPIPE : 
				/* 
				 * We will get SIGPIPE when we write to a named pipe that has been closed 
				 * by the client. This is only possible when the client is killed by an 
				 * unexpected signal and it has no chance to inform us that it no long 
				 * exists. This signal will simply be ignored. 
				 */
				continue;	
			case SIGCHLD : 

#ifdef DEBUG
syslog(LOG_ERR , "In signal thread: SIGCHLD catched");
#endif

				do_sig_chld(); 
				break;
			default : 
				syslog(LOG_ERR , 
					"In signal thread: Unexpected signal in sigwait, forced to quit");
				exit_nicely(1);
			}
		} else {
			syslog(LOG_ERR , "sigwait failed");
			exit_nicely(1);
		}
	}
}

/*
 * Called when SIGCHLD is delivered. This function waits for all zombie processes of 
 * the current running program, and runs pending programs if available cpus are 
 * enough to run them.
 * 
 * We must differentiate among several cases when we get a SIGCHLD: 
 * 1\. The child process failed before or when calling exec. Exit status will be 127 (
 *    I assume the program we are running won't generate this exit status).
 * 2\. The ssh process is prematurely terminated by SIGTERM in response to the 
 *    request of the correspondent client.
 * 3\. The program running in the HPC exits, with an exit status of 0 (succeed) 
 *	  or 1 (failed).
 *
 * Note: This is NOT a signal handler, so it doesn't matter to call asynchronous 
 * signal non-reentrant functions here.
 */
static void
do_sig_chld() 
{
	prog *pp;
	pid_t ssh_pid;
	int   status , exit_status , req_status;

	/* waitpid is used because we don't want to block. */
	while( (ssh_pid = waitpid(-1 , &status , WNOHANG)) > 0 ) {
		pthread_mutex_lock(&running_prog_lock);
		/* 
		 * We are doing a linear search to find the corresponding prog. In
		 * the future if necessary we can use a data structure like a hash 
		 * table or a search tree to fasten this search.
		 */
		list_for_each_entry(pp , &running_prog_list , lh) {
			if( ssh_pid == pp->ssh_pid ) {
				list_del(&pp->lh);
				pthread_mutex_unlock(&running_prog_lock);
				goto found;
			}
		}
		pthread_mutex_unlock(&running_prog_lock);

		/* If we are here, the program must be buggy. */
		syslog(LOG_ERR , 
			   "Fatal error: can't find the program corresponding " \
			   "to terminated child ssh process %ld" , 
			   pp->ssh_pid);
		exit_nicely(1);

	found:
		pthread_mutex_lock(&avail_cpu_lock);
		num_available_cpus += pp->ncpu;

#ifdef DEBUG
syslog(LOG_ERR ,  "In signal thread: a terminated program has released %d cpu(s) " \
	   "and now the system have %d cpu(s) available" , 
	   pp->ncpu , 
	   num_available_cpus);
#endif

		pthread_mutex_unlock(&avail_cpu_lock);
		if( WIFSIGNALED(status) ) {
			/* 
			 * We assume the ssh process is killed by a SIGTERM sent by us. If it is 
			 * killed by a signal mistakenly sent to it by other processes, the user
			 * might find that his actor is stopped even he hasn't asked to do so.
			 */
			req_status = REQUEST_STOPPED;
			pp->status = ACTOR_STOPPED;
		} else if( WIFEXITED(status) ) {
			exit_status = WEXITSTATUS(status);
			if(exit_status == 0) {
				req_status = REQUEST_SUCCEED;
				pp->status = ACTOR_FINISHED;
			} else if(exit_status == 127) {
				req_status = REQUEST_EXEC_FAILED;
				pp->status = ACTOR_FAILED;
			} else {
				req_status = REQUEST_FAILED;
				pp->status = ACTOR_FAILED;
			}
		} /* It's impossible for the child process to be stopped because its standard io
		   * is redirected to /dev/null and it doesn't have a control terminal. So we 
		   * don't test WIFSTOPPED. */

		notify_client(pp->client_pipe , req_status);
		/* pp will be freed in db thread after the db task is finished. */
		pp->destroy_after_use = 1;
		run_task(db_update_actor_status , 
				 pp ,
				 NULL ,
				 MUST_RUN_WHEN_EXIT , 
				 NO_SYNC);
	}

	/* Now we have some cpus released. See if we can run some pending progs. */
	while (1) {
		/* Remove a prog from the head of the pending prog list. */
		pthread_mutex_lock(&pending_prog_lock);
		if(list_empty(&pending_prog_list)) {
			/* No pending progs. Do nothing. */
			pthread_mutex_unlock(&pending_prog_lock);
			return;
		}
		pp = list_entry(pending_prog_list.next , prog , lh);
		list_del(pending_prog_list.next);
		pthread_mutex_unlock(&pending_prog_lock);

		/* 
		 * Try to run the pending prog with ssh and loop again if succeed (nonzero return from 
		 * run_prog_with_ssh indicates the prog is running). Otherwise, available cpus are 
		 * exhausted and we can return. Besides, if this prog can't be run it should be put 
		 * to the head of the pending prog list again. Therefore, a 0 is passed to 
		 * run_prog_with_ssh.
		 */
		if(!run_prog_with_ssh(pp , 0)) return;

#ifdef DEBUG
syslog(LOG_ERR , 
	   "In signal thread: a pending prog is running now, " \
	   "it uses %d cpu(s) to run and now the system have %d cpu(s) available" , 
		pp->ncpu , 
		num_available_cpus);
#endif

	}
}

/*
 * An auxiliary function that submits a task to the db thread and waits until the 
 * result is ready if sync is set.
 */
static void
run_task(void(*fn)(void* , void**) , 
		 void *param , 
		 void **result , 
		 int must_run , 
		 int sync)
{
	db_task *task = calloc(1 , sizeof(db_task));
	if(task == NULL) {
		syslog(LOG_ERR , "calloc failed when running tasks");
		exit_nicely(1);
	}

	task->finished = 0;
	task->fn = fn;
	task->param = param;
	task->result = result;
	task->must_run = must_run;
	task->sync = sync;

	/* Enqueue the newly created task. */
	pthread_mutex_lock(&db_task_lock);
	list_add_tail(&task->lh , &db_task_list);
	pthread_mutex_unlock(&db_task_lock);

	/* 
	 * Tell the db thread to run this task. It suffices to call pthread_cond_signal 
	 * here (pthread_cond_broadcast not needed) because only the db thread is waiting 
	 * for this signal. 
	 */
	pthread_cond_signal(&db_task_ready);

	/* 
	 * Don't wait for the task to finish if sync isn't set. Memory allocated for 
	 * an un-sync task will be freed in the db thread. 
	 */
	if(!sync) return;

	/* 
	 * Block waiting for the result of this task. Since we have only one lock 
	 * for results of all tasks, it is possible that when we are waked up we 
	 * find the task isn't finished.
	 */
	pthread_mutex_lock(&db_result_lock);
	while(task->finished == 0)
		pthread_cond_wait(&db_result_ready , &db_result_lock);
	pthread_mutex_unlock(&db_result_lock);

	/* 
	 * We don't need to remove this task from the list, it has already been 
	 * removed by the db thread. 
	 */
	free(task);
}

/*
 * Function run by the database accessing thread. This thread waits until the 
 * db_task_list becomes nonempty, then removes and runs the first task from this list, 
 * and wakes up the thread waiting for the result. If exit flag is set, it exits 
 * without running any tasks (The exit thread will handle tasks still in the list).
 * 
 * One reason to use a single thread for db access is that it is not allowed for 
 * two threads to use the same PGConn object concurrently. Had we allocated a PGConn 
 * object for each thread which needs to access db, it would have been a big 
 * headache to maintain these connection objects.
 * 
 * Another reason, which might not be so obvious, is that we must ensure 
 * certain order when updating database. For example, the main thread may set
 * the status of an actor to running while the signal processing thread may
 * set the status of the same actor to finished. If this actor's program 
 * finishes quickly enough the order of these two updates might be reversed,
 * which is unacceptable. By using a single db thread and a single task list, 
 * such unfortunate events can be effectively avoided.
 *
 * Performance might suffer a little since all db operations are serialized,
 * which will not be the case if the connection-per-thread pattern is used.
 * However, if we do perceive such performance degradation, we can run more 
 * than one such threads and allocated a dedicated connection for each of
 * them. This effectively implements a connection pool. Fortunately, currently 
 * it doesn't seem that we need such a complex solution.
 */
static void*
db_thr_fn(void *arg)
{	
	while(1) {
#ifdef DEBUG
syslog(LOG_ERR , "In db thread: start waiting for new db task");
#endif
		/* Block waiting for tasks, but only when we are not required to exit. */
		pthread_mutex_lock(&db_task_lock);
		while(list_empty(&db_task_list) && !exit_flag)
			pthread_cond_wait(&db_task_ready , &db_task_lock);

#ifdef DEBUG
syslog(LOG_ERR , exit_flag ? 
		"In db thread: db thread is asked to exit" : 
		"In db thread: get a new db task");
#endif

		/* 
		 * If waked up by a thread calling exit_nicely (exit_flag set),
		 * release db_task_lock and exit.
		 */
		if(exit_flag) {
			pthread_mutex_unlock(&db_task_lock);
			pthread_exit((void*)0);
		}

		db_task *task = list_entry(db_task_list.next , db_task , lh);
		list_del(db_task_list.next);	
		pthread_mutex_unlock(&db_task_lock);

		/* 
		 * Run this task. The db task lock has been released at this point 
		 * so other threads are free to put new tasks on the list. 
		 */
		(*task->fn)(task->param , task->result);

		/* 
		 * Announce that a task has been finished, if this task's sync flag
		 * is set (which means the thread which submitted this task is blocked
		 * waiting for it to be finished).
		 * Note: Broadcast is necessary here because we are not sure which 
		 * thread's task is finished. If more than one thread is waiting
		 * and pthread_cond_signal is used and the signal is only sent to 
		 * the thread whose task is still awaiting, the thread that 
		 * should be signaled may wait indefinitely. With 
		 * pthread_cond_broadcast, all threads are waked up, and if a thread
		 * finds that its task is not finished, it just sleeps again.
		 */
		if(task->sync) {
			pthread_mutex_lock(&db_result_lock);
			task->finished = 1;
			pthread_mutex_unlock(&db_result_lock);
			pthread_cond_broadcast(&db_result_ready);

#ifdef DEBUG
syslog(LOG_ERR , "In db thread: a task is finished, now signaling all waiting threads");
#endif

			/* The submitter will free the memory allocated for task. */
		} else {
			/* The submitter doesn't wait for it and we should take care of the memory. */
			free(task);
		}
	}
}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Wfmgd2%3Faction=edit.html) - [History](Wfmgd2%3Faction=diff.html) - [Print](Wfmgd2%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 03:51 PM</div>

</div>