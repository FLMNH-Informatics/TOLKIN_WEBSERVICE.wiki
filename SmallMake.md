<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.SmallMake"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](SmallMake.html)
*   [Edit](SmallMake%3Faction=edit.html)
*   [History](SmallMake%3Faction=diff.html)
*   [Print](SmallMake%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# SmallMake

</div>

<div id="wikitext">

<pre class="brush: bash">#!/bin/bash

#We should use makefile later and only keep other parts.
CLI_FILE="wfcli2.c"
DMN_FILE="wfmgd2.c"
CLI_TARGET="wfcli"
DMN_TARGET="wfmgd"
GCC_FLAGS="-W -Wall -g"
PG_INCLUDE_DIR=/usr/local/pgsql/include
PG_LIBRARY_DIR=/usr/local/pgsql/lib

#Test if root privilege is available
if [ "$UID" -ne 0 ]
then
	echo "Must be root."
	exit 1
fi

#Test if the target file exists
if [ ! -f "$CLI_FILE"  ]
then
	echo "No such file ${CLI_FILE}"
	exit 1
fi

if [ ! -f "$DMN_FILE" ]
then
	echo "No such file ${DMN_FILE}"
	exit 1
fi

#Test if pg_config exists.
if pg_config &> /dev/null
then 
	PG_INCLUDE_DIR=`pg_config --includedir`
	PG_LIBRARY_DIR=`pg_config --libdir`
else 
	echo "Can't find pg_config,"
	echo "Will use /usr/local/pgsql/include as include directory,"
	echo "and /usr/local/pgsql/lib as library directory."
fi

rm -rf ${CLI_TARGET} ${DMN_TARGET} 
rm -rf ${CLI_TARGET}.dSYM ${DMN_TARGET}.dSYM

gcc -o ${CLI_TARGET} ${GCC_FLAGS} -I${PG_INCLUDE_DIR} -L${PG_LIBRARY_DIR} ${CLI_FILE} -lpq -pthread

#This works for MacOS. For Linux it should be stat -c %U
if [ $? -eq 0 ]
then
	chown `stat -f %u ${CLI_FILE}` ${CLI_TARGET}
	chmod 700 ${CLI_TARGET}
else
	echo "Compiling failed."
	exit 1
fi

gcc -o ${DMN_TARGET} ${GCC_FLAGS} -I${PG_INCLUDE_DIR} -L${PG_LIBRARY_DIR} ${DMN_FILE} synchronize2.c -lpq -pthread

#Set daemon program as set-user-id and set-group-id
if [  $? -eq 0 ]
then
	chmod u+s ${DMN_TARGET}
else
	echo "Compiling failed."
	exit 1
fi
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](SmallMake%3Faction=edit.html) - [History](SmallMake%3Faction=diff.html) - [Print](SmallMake%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 03:52 PM</div>

</div>