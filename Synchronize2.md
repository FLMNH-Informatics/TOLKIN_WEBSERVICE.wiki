<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Synchronize2"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Synchronize2.html)
*   [Edit](Synchronize2%3Faction=edit.html)
*   [History](Synchronize2%3Faction=diff.html)
*   [Print](Synchronize2%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Synchronize2

</div>

<div id="wikitext">

<pre class="brush: plain">#include <sys/types.h>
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
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Synchronize2%3Faction=edit.html) - [History](Synchronize2%3Faction=diff.html) - [Print](Synchronize2%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 03:43 PM</div>

</div>