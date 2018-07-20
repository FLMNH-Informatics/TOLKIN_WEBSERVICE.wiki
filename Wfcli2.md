<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Wfcli2"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Wfcli2.html)
*   [Edit](Wfcli2%3Faction=edit.html)
*   [History](Wfcli2%3Faction=diff.html)
*   [Print](Wfcli2%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Wfcli2

</div>

<div id="wikitext">

<pre class="brush: plain"> 
/*
 * Name: wfcli.c
 * Version: 0.1
 * Author: Haijun Zhu
 * Date: 2-6-2010
 * Description: Trigger the execution of an actor and wait for
 *              its termination status.
 * 		  This program is invoked by every Kepler workflow actors, 
 *		with their names and ids of its associated workflows. It 
 *		communicates with the master daemon by a pair of named pipes.
 *		  A well-known named pipe, /tmp/wfmgd, must be opened by the 
 *		master daemon for read/write before invoking this program. The 
 *		first thing this program does is create and open another named 
 *      pipe, /tmp/wfcli.[pid], where pid is its process id, for its 
 *      exclusive communication with the master daemon.
 *		  The reason to open the exclusive named pipe before sending the 
 *      request is to avoid the time window between sending the request 
 *      and opening the exclusive named pipe. If the master daemon sends 
 *      back responses in this time window it will write to a still-not-
 *      open named pipe, which caused SIG_PIPE being generated.
 *		  Then, the program opens in nonblocking and write-only mode the 
 *      well-known named pipe and writes to it its exclusive named pipe
 *      and incoming parameters, that is, a pair of actor name and workflow 
 *      id. The well-known named pipe is supposed to be opened by the 
 *      master daemon already when this program runs, thus this program 
 *      doesn't wait for it to be ready for writing by specifying 
 *      nonblocking mode. If, however, the well-known pipe isn't open, trying
 *		to open it in nonblocking and write-only mode returns -1 and errno 
 *		is set to ENXIO. This program will check for this situation and 
 *		exits.
 *		  Then, this program reads its exclusive named pipe and blocks if 
 *		the master daemon doesn't finish processing its request yet (which 
 *		is quite possible).
 *		  Normally, the master daemon is blocked at the well-known named pipe 
 *		waiting for incoming requests when this program writes to it. 
 *		Thus, it begins processing the request and after it is done, 
 *		writes to the exclusive named pipe the processing result. This 
 *		program, while being blocked waiting for response from the master 
 *		daemon, reads the result and returns.
 *		  The above mechanism works well if nothing goes wrong. However, 
 *		what happens if either this program or the master daemon exits 
 *		unexpectedly? 
 *		  Termination of a process causes all its open files being closed.
 *		If the master daemon terminates, the well-known named pipe will be
 *		closed. Writing to it from this program after the termination of 
 *		the master daemon causes a SIG_PIPE being sent to it. As stated 
 *		before, this program has already installed a SIG_PIPE handler so 
 *		this is not a problem.
 *		  If this program is blocked waiting for the master daemon to write
 *		to its exclusive named pipe when the master daemon terminates, the
 *		response that it is waiting for will never come, and it will block 
 * 		forever. The master daemon avoids such situation by installing an 
 *		exit handler which sends a response containing a piece of information
 *		representing that the master daemon exits unexpectedly to all 
 *		blocking processes of this program. This program, upon receiving
 *		such information from its exclusive named pipe, knows something 
 *		happened in the master daemon and exits with a failure status.
 *		  On the contrary, if this program terminates unexpectedly after it 
 *		sends its request to the master daemon and before the master daemon 
 *		finishes processing it (assuming the master daemon works properly 
 *		during this period), sooner or later the master daemon finishes 
 *		processing the request and writes to a chosen exclusive named pipe, 
 *		which is closed. The master daemon gets a SIG_PIPE because it 
 *		writes to an already closed named pipe.
 *		  We could have installed a signal handler for the master daemon to 
 *		handle this situation. However, we could do more. We also install an
 *		exit handler for this program which sends only the exclusive named pipe 
 *		of this program to the well-known named pipe. When the master daemon
 *		reads a message from the well-known pipe containing only a named pipe 
 *		and it finds that this named pipe is waiting for its response right now, 
 *		it knows that this process is going to exit and it will not send
 *		response to it any more. However, we still handle SIG_PIPE in the 
 *		master daemon in case this program terminates before its exit 
 *		handler is installed (and possibly other faulty situations).
 *		  Note that if this program gets its repsonse from the master daemon
 *		and exits normally, the exit handler should not tell the master daemon 
 *		that this program doesn't want response from it, which will confuse the
 *		master daemon. we set up a flag to indicate whether the master daemon
 *		should be notified or not.
 *		  By enforcing the above communication protocol it is hoped that this 
 *		program work smoothly with the master daemon.
 */
#include <limits.h>
#include <stdlib.h>
#include <stdio.h>
#include <unistd.h>
#include <ctype.h>
#include <fcntl.h>
#include <string.h>
#include <errno.h>
#include <signal.h>
#include <sys/stat.h>

#include "wf.h"

static void sig_pipe(int);
static void sig_term(int);
static void exit_handler();

static char client_pipe[128];
static int  notify_master = 0;
static int  master_pipe_fd;

int
main(int argc , char *argv[])
{
	struct stat		 master_stat , 
	           		 client_stat;
	struct sigaction sa1 , sa2;
	int              separator = ' ';
	char      		*actor_name = NULL;
	char			 pipe_buf[PIPE_BUF];
	int  	    	 c , n ,
	     	    	 client_pipe_fd ,
		        	 retry = 5;
	char			 response;
	long        	 wf_id = -1L;

	/* Let getopt return a ? to indicate an error. */
	opterr = 0;

	while( (c = getopt(argc , argv , "w:a:")) != -1 ) {
		switch(c) {
			case 'w' :
				sscanf(optarg , "%ld" , &wf_id);
				break;
			case 'a' :
				actor_name = optarg;
				break;
			case '?' :
				if( optopt == 'w' )
					fprintf(stderr , "Option -%c requires a workflow id as argument.\n" , optopt);
				else if( optopt == 'a' )
					fprintf(stderr , "Option -%c requires an actor name as argument.\n" , optopt);
				else if( isprint (optopt) )
					fprintf(stderr , "Unknown option '-%c'.\n" , optopt);
				else
					fprintf(stderr , "Unknown option character '\\x%x'.\n" , optopt);
				exit(1);
			default :
				exit(1);
		}
	}

	if( wf_id <= 0 ) {
		fprintf(stderr , "Can't read workflow id.\n");
		exit(1);
	}

	/* Install the exit handler. */
	if( atexit(exit_handler) != 0 ) {
		fprintf(stderr , "Can't install exit handler.\n");
		exit(1);
	}

	/* Install signal handlers. */
	memset(&sa1 , 0 , sizeof(struct sigaction));
	memset(&sa2 , 0 , sizeof(struct sigaction));
	sa1.sa_handler = sig_pipe;
	sigemptyset(&sa1.sa_mask);
	sa1.sa_flags = 0;
	if( sigaction(SIGPIPE , &sa1 , NULL) == -1 ) {
		fprintf(stderr , "Can't install signal handler for SIGPIPE.\n");
		exit(1);
	}
	sa2.sa_handler = sig_term;
	sigemptyset(&sa2.sa_mask);
	sa2.sa_flags = 0;
	if( sigaction(SIGTERM , &sa2 , NULL) == -1 ) {
		fprintf(stderr , "Can't install signal handler for SIGTERM.\n");
		exit(1);
	}

	sprintf(client_pipe , "%s%05d" , WFCLI_FIFO , getpid());
	/* Try delete it first. */
	unlink(client_pipe);
	/* Create the client named pipe. */
	while( mkfifo(client_pipe , S_IRWXU) == -1 && retry-- > 0) {
		if( errno == EEXIST ) {
			/* If a directory entry with the same name still
			   exists, try delete it again. */
			if( unlink(client_pipe) == -1 ) {
				fprintf(stderr , "Can't delete a temporary file.\n");
				exit(1);
			}
		} else {
			fprintf(stderr , "Can't create named pipe.\n");
			exit(1);
		}
	}

	if( (client_pipe_fd = open(client_pipe , O_RDWR)) == -1 ) {
		fprintf(stderr , "Can't open the client named pipe.\n");
		exit(1);
	}
	/* If the master named pipe isn't ready for writing, we don't want to
	   block waiting for it. We just exit and tell the user he should 
	   start it first. */
	if( (master_pipe_fd = open(WFMGD_FIFO , O_WRONLY|O_NONBLOCK)) == -1 ) {
		if( errno == ENXIO ) {
			fprintf(stderr , "Master named pipe isn't open.\n");
			exit(1);
		} else {
			fprintf(stderr , "Can't open the master named pipe.\n");
			exit(1);
		}
	}

	/* 
	 * Make sure we really get two pipe descriptors. Both client and master fd that 
	 * we just get might not be a named pipe. For example, if some process slipped 
	 * in between the call to mkfifo and open, deleted and recreated the client
	 * named pipe file, we may open it as a regular file. 
	 */
	if( fstat(client_pipe_fd , &client_stat) == -1 ||
	    fstat(master_pipe_fd , &master_stat) == -1 ) {
		fprintf(stderr , "Can't stat.\n");
		exit(1);
	} else {
		if( !S_ISFIFO(client_stat.st_mode) || !S_ISFIFO(master_stat.st_mode) ) {
			fprintf(stderr , "Not a named pipe.\n");
			exit(1);
		}
	}

	/* The message to be sent to the server. */
	sprintf(pipe_buf , "%s%c%ld%c%s" , client_pipe , separator , 
		wf_id , separator , actor_name);

	/* Before we sent the request to the master daemon, we set the notify
	   flag to true. From that point until we get the response, if this 
	   program exits unexpectedly, the exit handler will notify the 
	   master daemon that we are not interested in the response. 
	   Note: there exists a window between setting this flag and being 
	   blocked waiting for the reply. If a signal is caught in this window
	   and causes this program to exit, the exit handler will notify 
	   the master daemon, however this program's exclusive named pipe
	   is not on the waiting list of the master daemon. We could have
	   block and unblock all signals to eliminate this time window, but 
	   this is a little overkilling and this makes us unable to kill 
	   this program when it is blocked. Therefore, the master daemon is 
	   responsible for this: if the master daemon received a request asking
	   for it to stop sending response to a named pipe which is not on 
	   its list, it just ignores it. */
	notify_master = 1;

	/* Write to the well-known named pipe the following information, 
	   seperated by space: 
	   filename of the exclusive named pipe, 
	   workflow id, and
	   actor name. */
	n = strlen(pipe_buf);
	if(write(master_pipe_fd , pipe_buf , n) != n) {
		fprintf(stderr , "Writing to the master named pipe failed.\n");
		notify_master = 0;
		exit(1);
	} 

#ifdef DEBUG
	else
		fprintf(stderr , 
				"The following message has been written to the master pipe: %s.\n" , 
				pipe_buf);	
#endif

	/* Read from the exclusive named pipe. we might be blocked here for some time. 
	   Note: this system call might be interrupted by signals and we
	   don't try to restart it because if this happens we assume the 
	   user of this program wants to exit (if we handle other signals 
	   that are meaningful, we may need to restart this read system call
	   when those signals are caught). */
	if( (n = read(client_pipe_fd , pipe_buf , PIPE_BUF)) == -1 ) {
		fprintf(stderr , "Reading from the exclusive named pipe failed.\n");
		exit(1);
	}

	/* Now we get response from the master daemon. Reset the flag first. 
	   Note: here is another window between this program wakes up from
	   the block reading and the flag is set to 0\. If a signal is caught
	   in this window and causes this program to exit, the exit handler
	   will notify the master daemon, however this program's exclusive 
	   named pipe has just been deleted from the master daemon's waiting
	   list. If this happens the master daemon just ignores the request. */
	notify_master = 0;

	pipe_buf[n] = '\0';
	sscanf(pipe_buf , "%c" , &response);
	switch(response) {
		case REQUEST_SUCCEED : 
			exit(0);
		case REQUEST_FAILED :
			fprintf(stderr , 
					"The command failed and returned a nonzero exit status.\n");
			exit(1);
		case REQUEST_ACTOR_NOT_FOUND : 
			fprintf(stderr , 
					"Can't find the specified actor.\n");
			exit(1);
		case REQUEST_ILLEGAL_ACTOR_STATUS :
			fprintf(stderr , 
					"Can't start the actor because it is not in the not-started status.\n");
			exit(1);
		case REQUEST_EXEC_FAILED : 
			fprintf(stderr , 
					"Failed to execute the command corresponding to the selected actor.\n");
			exit(1);
		case REQUEST_MASTER_QUIT :
			fprintf(stderr , 
					"The master daemon exits unexpectedly.\n");
			exit(1);
		default : 
			fprintf(stderr , 
					"Unrecognizable return status from the master daemon: %d.\n" , 
					response);
			exit(1);
	}

	/* Impossible to be here. */
	exit(127);
}

/*
 * Signal handler for SIGPIPE.
 * In this program we write to the exclusive named pipe and the well-known
 * named pipe. The former is controlled by us so writing to it should not
 * have any problem. Therefore the only chance that we get a SIGPIPE is if
 * we write to the well-known named pipe while it is not open.
 */
static void
sig_pipe(int signo)
{

#ifdef DEBUG
fprintf(stderr , "SIGPIPE received, master daemon might not work properly.\n");
#endif

	exit(1);
}

static void
sig_term(int signo)
{

#ifdef DEBUG
fprintf(stderr , "SIGTERM received , quit now.\n");
#endif
	/* call the exit handler before terminate. */
	exit(1);
}

static void
exit_handler()
{
	struct sigaction sa;

	/* 
	 * Remove the client pipe from the file system. Ignore possible
	 * error because it might not get created at all. 
	 */
	unlink(client_pipe);

#ifdef DEBUG
fprintf(stderr , "exit handler called, named pipe file %s deleted.\n" , client_pipe);
#endif

	/* Let the master daemon know that we are exiting and don't want
	   the response any more. */
	if(notify_master) {
		/* 
		 * Ignore SIGPIPE. If master daemon doesn't exist at this time, 
		 * we will get a SIGPIPE when we write to the well-known pipe. 
		 * It does no harm, but it is better to deal with it.
		 */
		memset(&sa , 0 , sizeof(struct sigaction));
		sa.sa_handler = SIG_IGN;
		sigemptyset(&sa.sa_mask);
		sa.sa_flags = 0;
		sigaction(SIGPIPE , &sa , NULL);

		write(master_pipe_fd , client_pipe , strlen(client_pipe));
	}

	/* The operating system will take care of closing all opened fds. */
}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Wfcli2%3Faction=edit.html) - [History](Wfcli2%3Faction=diff.html) - [Print](Wfcli2%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 03:38 PM</div>

</div>