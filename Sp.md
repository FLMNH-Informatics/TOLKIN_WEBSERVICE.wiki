<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Sp"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Sp.html)
*   [Edit](Sp%3Faction=edit.html)
*   [History](Sp%3Faction=diff.html)
*   [Print](Sp%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Sp

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<sp:service-provider
	xmlns="http://tolkin.org/service-provider"
	xmlns:sp="http://tolkin.org/service-provider"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <sp:types>
        <sp:type name="fasta"/>
        <sp:type name="genbank"/>
        <sp:type name="phylip"/>
        <sp:type name="html"/>
    </sp:types>
    <sp:type-translation from="fasta" to="phylip"/>
    <sp:program name="muscle" group="multi-alignment">
         <sp:input name="sequenceInput" type="fasta" optional="false">
            <sp:comment>sequence file to be aligned</sp:comment> 
            <sp:alternative-type name="genbank"/>
         </sp:input>
        <sp:parameter name="fastMode" optional="true" default="false" xsi:type="BooleanParameter"/>
        <sp:output name="alignResult" type="fasta">
            <sp:comment>aligned sequence</sp:comment>
            <sp:alternative-type name="html"/>
            <sp:alternative-type name="phylip"/>
        </sp:output>
    </sp:program>
</sp:service-provider>

</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Sp%3Faction=edit.html) - [History](Sp%3Faction=diff.html) - [Print](Sp%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:37 PM</div>

</div>