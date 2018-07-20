<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.ShellBuilder"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](ShellBuilder.html)
*   [Edit](ShellBuilder%3Faction=edit.html)
*   [History](ShellBuilder%3Faction=diff.html)
*   [Print](ShellBuilder%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# ShellBuilder

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh;

import edu.ufl.flmnh.WorkflowBuilder.AbstractActor;

abstract class ShellBuilder {

	public static String WORKING_DIR_ENVIRONMENT_VIRIABLE = 
		"$ROOT_WORKING_DIR";

	public ShellBuilder() {
		builder = new StringBuilder();
	}

	/* A StringBuilder where the shell command is being built. */
	protected StringBuilder builder;

	/* 
	 * Build the shell command for abstract actor aa.
	 */
	public abstract String doBuild(AbstractActor aa);

	/* 
	 * Determine how many CPUs are needed for running this actor. Should
	 * be overriden if a shell builder determines the number of cpus 
	 * according to the user supplied command and its parameters.
	 */
	public int getNumberOfCPUs() {
		return 1;
	}

	/* 
	 * Make the root directory for the actor and cd to it. This is the 
	 * first step for each actor.
	 */
	protected void makeRoot() {
		builder.append("mkdir -p " + WORKING_DIR_ENVIRONMENT_VIRIABLE + "; ");
		builder.append("cd " + WORKING_DIR_ENVIRONMENT_VIRIABLE + "; ");
	}
}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](ShellBuilder%3Faction=edit.html) - [History](ShellBuilder%3Faction=diff.html) - [Print](ShellBuilder%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:03 PM</div>

</div>