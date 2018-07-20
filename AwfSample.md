<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AwfSample"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AwfSample.html)
*   [Edit](AwfSample%3Faction=edit.html)
*   [History](AwfSample%3Faction=diff.html)
*   [Print](AwfSample%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AwfSample

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<awd:workflow xmlns:awd="http://tolkin.org/awf/definition" name="test" owner="hzhu">
	<awd:actor name="Muscle1" program="muscle">
		<awd:input name="fastaInput" type="fasta"/>
		<awd:output name="alignOutput" type="phylip-interleaved"/>
	</awd:actor>
	<awd:actor name="RAxML1" program="RAxML">
		<awd:parameter name="likelihoodEpsilon" value="0.00001"/>
		<awd:parameter name="nucleotideSubstitutionModel" value="GTRCAT"/>
	</awd:actor>
	<awd:relation name="relation1"/>
	<awd:link actor="Muscle1" port="alignOutput" type="out" relation="relation1"/>
	<awd:link actor="RAxML1" port="sequenceFileInput" type="in" relation="relation1"/>
</awd:workflow>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AwfSample%3Faction=edit.html) - [History](AwfSample%3Faction=diff.html) - [Print](AwfSample%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:35 PM</div>

</div>