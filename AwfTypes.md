<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AwfTypes"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AwfTypes.html)
*   [Edit](AwfTypes%3Faction=edit.html)
*   [History](AwfTypes%3Faction=diff.html)
*   [Print](AwfTypes%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AwfTypes

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<xsd:schema 
	xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
	xmlns="http://tolkin.org/awf/types" 
	attributeFormDefault="unqualified" 
	elementFormDefault="qualified" 
	targetNamespace="http://tolkin.org/awf/types">
    <xsd:complexType name="ArrayOfLong">
        <xsd:sequence>
            <xsd:element maxOccurs="unbounded" minOccurs="0" name="item" type="xsd:long"/>
        </xsd:sequence>
    </xsd:complexType>
    <xsd:simpleType name="WorkflowStatus">
        <xsd:restriction base="xsd:string">
            <xsd:enumeration value="not-started"/>
            <xsd:enumeration value="failed-to-start"/>
            <xsd:enumeration value="running"/>
            <xsd:enumeration value="stopped"/>
            <xsd:enumeration value="finished"/>
            <xsd:enumeration value="failed"/>
        </xsd:restriction>
    </xsd:simpleType>
    <xsd:simpleType name="ActorStatus">
        <xsd:restriction base="xsd:string">
            <xsd:enumeration value="not-started"/>
            <xsd:enumeration value="pending"/>
            <xsd:enumeration value="running"/>
            <xsd:enumeration value="finished"/>
            <xsd:enumeration value="failed"/>
        </xsd:restriction>
    </xsd:simpleType>
</xsd:schema>

</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AwfTypes%3Faction=edit.html) - [History](AwfTypes%3Faction=diff.html) - [Print](AwfTypes%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:36 PM</div>

</div>