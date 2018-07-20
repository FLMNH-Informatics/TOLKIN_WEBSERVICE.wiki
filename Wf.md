
<pre class="brush: plain">#ifndef __WORKFLOW_H
#define __WORKFLOW_H

#include &lt;sys/types.h&gt;

/* Status of actor stored in database. */
#define ACTOR_NOT_STARTED 1
#define ACTOR_PENDING     2
#define ACTOR_RUNNING     3
#define ACTOR_FINISHED    4
#define ACTOR_FAILED      5
#define ACTOR_STOPPED     6

/* Status of workflow stored in database. */
#define WORKFLOW_NOT_STARTED     1
#define WORKFLOW_FAILED_TO_START 2
#define WORKFLOW_RUNNING         3
#define WORKFLOW_FINISHED        4
#define WORKFLOW_FAILED          5
#define WORKFLOW_STOPPED         6

/* Status of the request sent by wfcli. */
#define REQUEST_SUCCEED              0
#define REQUEST_FAILED               1
#define REQUEST_ACTOR_NOT_FOUND      2  /* can't find the actor */
#define REQUEST_ILLEGAL_ACTOR_STATUS 3  /* status of the actor prohibits it from fulfilling 
                                           the current request. For example, try to start an
										   actor not in ACTOR_NOT_STARTED status */
#define REQUEST_EXEC_FAILED          4  /* can't exec the command */
#define REQUEST_MASTER_QUIT          5  /* master daemon forced to quit */
#define REQUEST_STOPPED              6  /* stopped by the sending client. */

/* Whether a db task must be run after submitted even when program crashed. */
#define MUST_RUN_WHEN_EXIT      1
#define CAN_CANCEL_WHEN_EXIT    0

/* Whether the submitter must wait until a db task is finished. */
#define SYNC      1
#define NO_SYNC   0

#define NCPU 16
#define LOCKFILE "/var/run/wfmgd.pid"
#define LOCKMODE (S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)

#define WFMGD_FIFO "/tmp/wfmgd"
#define WFCLI_FIFO "/tmp/wfcli."

#define DEBUG

/* 
 * Funtion prototypes for synchronization between child and parent 
 * processes. The parent part returns a success status so that the
 * parent can exit nicely. The child will exit directly if error 
 * occurs.
 */
void TELL_WAIT(void);
void TELL_PARENT(pid_t pid);
void WAIT_PARENT(void);
int TELL_CHILD(pid_t pid);
int WAIT_CHILD(void);

#endif
</pre>
