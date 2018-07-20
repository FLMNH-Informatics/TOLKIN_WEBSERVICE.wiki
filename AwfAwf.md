<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AwfAwf"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AwfAwf.html)
*   [Edit](AwfAwf%3Faction=edit.html)
*   [History](AwfAwf%3Faction=diff.html)
*   [Print](AwfAwf%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AwfAwf

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<xsd:schema xmlns="http://www.w3.org/2001/XMLSchema"
		xmlns:xsd="http://www.w3.org/2001/XMLSchema"
		xmlns:awd="http://tolkin.org/awf/definition"
		targetNamespace="http://tolkin.org/awf/definition"
		elementFormDefault="qualified"
		attributeFormDefault="unqualified">
	<xsd:annotation>
		<xsd:documentation>
			Schema for instances of abstract workflows.
		</xsd:documentation>
	</xsd:annotation>

	<xsd:element name="workflow">
		<xsd:complexType>
			<xsd:sequence>
				<xsd:element name="actor" type="awd:ActorType" minOccurs="1" maxOccurs="unbounded"/>
				<xsd:element name="relation" type="awd:RelationType" minOccurs="0" maxOccurs="unbounded"/>
				<xsd:element name="link" type="awd:LinkType" minOccurs="0" maxOccurs="unbounded"/>
			</xsd:sequence>
			<xsd:attribute name="name" type="xsd:string" use="required"/>
			<xsd:attribute name="owner" type="xsd:string" use="required"/>
		</xsd:complexType>

		<!-- Actor name must be unique -->
		<xsd:unique name="actorNameUnique">
			<xsd:selector xpath="awd:actor"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<!-- Relation name must be unique -->
		<xsd:unique name="relationNameUnique">
			<xsd:selector xpath="awd:relation"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<xsd:key name="actorNameKey">
			<xsd:selector xpath="awd:actor"/>
			<xsd:field xpath="@name"/>
		</xsd:key>

		<xsd:key name="relationNameKey">
			<xsd:selector xpath="awd:relation"/>
			<xsd:field xpath="@name"/>
		</xsd:key>

		<!-- The actor attribute of link must come from
			 existing actors -->
		<xsd:keyref name="actorNameKeyRef" refer="awd:actorNameKey">
			<xsd:selector xpath="awd:link"/>
			<xsd:field xpath="@actor"/>
		</xsd:keyref>

		<!-- The relation attribute of link must come from
			 existing relations -->
		<xsd:keyref name="relationNameRef" refer="awd:relationNameKey">
			<xsd:selector xpath="awd:link"/>
			<xsd:field xpath="@relation"/>
		</xsd:keyref>
	</xsd:element>

	<xsd:complexType name="ActorType">
		<xsd:sequence>
			<xsd:element name="input" type="awd:InputType" 
				minOccurs="0" maxOccurs="unbounded"/>
			<xsd:element name="parameter" type="awd:ParameterType" 
				minOccurs="0" maxOccurs="unbounded"/>
			<xsd:element name="output" type="awd:OutputType"
				minOccurs="0" maxOccurs="unbounded"/>	
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="program" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="RelationType">
		<xsd:attribute name="name" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="LinkType">
		<xsd:attribute name="actor" type="xsd:string" use="required"/>
		<xsd:attribute name="port" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="awd:InOrOut" use="required"/>
		<xsd:attribute name="relation" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:simpleType name="InOrOut">
		<xsd:restriction base="xsd:string">
			<xsd:enumeration value="in"/>
			<xsd:enumeration value="out"/>
		</xsd:restriction>
	</xsd:simpleType>

	<xsd:complexType name="InputType">
		<xsd:sequence>
			<xsd:element name="value" type="xsd:string" minOccurs="0" maxOccurs="1"/>
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="xsd:string" use="optional"/>
	</xsd:complexType>

	<xsd:complexType name="ParameterType">
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="value" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="OutputType">
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="xsd:string" use="optional"/>
	</xsd:complexType>
</xsd:schema>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AwfAwf%3Faction=edit.html) - [History](AwfAwf%3Faction=diff.html) - [Print](AwfAwf%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:33 PM</div>

</div>