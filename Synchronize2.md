
#include <sys/types.h>
#include <unistd.h>
#include <syslog.h>
#include <errno.h>
#include <string.h>
#include <stdlib.h>

#include "wf.h"

/*
 * Name: synchronize2.c
 * Version: 0.1
 * Author: Haijun Zhu
 * Date: 2-26-2010
 * Description: Provides synchronization between child and parent 
 		process using pipes. This is from APUEv2 Chapter 15, 
		Section 2, with minor modifications so that a status is 
		returned instead of exit directly in parent, and syslog is
		used when error happens.
 */

static int pfd1[2] , pfd2[2];

void
TELL_WAIT(void)
{
	if(pipe(pfd1) < 0 || pipe(pfd2) < 0) {
		syslog(LOG_ERR , 
			"Can't create pipes for parent-child synchronization");	
		exit(1);
	}
}

void
TELL_PARENT(pid_t pid)
{
	if(write(pfd2[1] , "c" , 1) != 1) {
		syslog(LOG_ERR , 
			"Child write error in parent-child synchronization");
		exit(1);
	}
}

void
WAIT_PARENT(void)
{
	char	c;
	if( read(pfd1[0] , &c , 1) != 1 ) {
		syslog(LOG_ERR , 
			"Child read error in parent-child synchronization");
		exit(1);
	}

	if( c != 'p' ) {
		syslog(LOG_ERR , "Synchronization error in child");
		exit(1);
	}
}

int
TELL_CHILD(pid_t pid)
{
	if(write(pfd1[1] , "p" , 1) != 1) {
		syslog(LOG_ERR , 
			"Parent write error in parent-child synchronization");
		return 1;
	}

	return 0;
}

int
WAIT_CHILD(void)
{
	char	c;
	if(read(pfd2[0] , &c , 1) != 1) {
		syslog(LOG_ERR , 
			"Parent read error in parent-child synchronization");
		return 1;
	}

	if(c != 'c') {
		syslog(LOG_ERR , "Synchronization error in parent");
		return 1;
	}

	return 0;
}

