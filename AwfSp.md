<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AwfSp"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AwfSp.html)
*   [Edit](AwfSp%3Faction=edit.html)
*   [History](AwfSp%3Faction=diff.html)
*   [Print](AwfSp%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AwfSp

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<xsd:schema xmlns="http://www.w3.org/2001/XMLSchema"
		xmlns:xsd="http://www.w3.org/2001/XMLSchema"
		xmlns:sp="http://tolkin.org/service-provider"
		targetNamespace="http://tolkin.org/service-provider"
		elementFormDefault="qualified"
		attributeFormDefault="unqualified">
	<xsd:annotation>
		<xsd:documentation>
			Schema for service provider description document.
		</xsd:documentation>
	</xsd:annotation>

	<xsd:element name="service-provider">
		<xsd:complexType>
			<xsd:sequence>
				<xsd:element name="types" type="sp:TypesType" minOccurs="1" maxOccurs="unbounded"/>
				<!-- Type translation functionality is optional -->
				<xsd:element name="type-translation" type="sp:TypeTranslationType" 
					minOccurs="0" maxOccurs="unbounded"/>
				<xsd:element ref="sp:program" minOccurs="1" maxOccurs="unbounded"/>
			</xsd:sequence>
		</xsd:complexType>

		<!-- Type name must be unique -->
		<xsd:unique name="typeNameUnique">
			<xsd:selector xpath="sp:types/sp:type"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<!-- Program name must be unique -->
		<xsd:unique name="programNameUnique">
			<xsd:selector xpath="sp:program"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<xsd:key name="typeNameKey">
			<xsd:selector xpath="sp:types/sp:type"/>
			<xsd:field xpath="@name"/>
		</xsd:key>

		<!-- The from and to attribute of type-translation 
		     must come from existing types -->
		<xsd:keyref name="fromKeyRef" refer="sp:typeNameKey">
			<xsd:selector xpath="sp:type-translation"/>
			<xsd:field xpath="@from"/>
		</xsd:keyref>

		<xsd:keyref name="toKeyRef" refer="sp:typeNameKey">
			<xsd:selector xpath="sp:type-translation"/>
			<xsd:field xpath="@to"/>
		</xsd:keyref>

		<xsd:keyref name="acceptTypeRef" refer="sp:typeNameKey">
			<xsd:selector xpath="sp:program/sp:input/sp:accept-type"/>
			<xsd:field xpath="@name"/>
		</xsd:keyref>

		<xsd:keyref name="alternativeTypeRef" refer="sp:typeNameKey">
			<xsd:selector xpath="sp:program/sp:output/sp:alternative-type"/>
			<xsd:field xpath="@name"/>
		</xsd:keyref>
	</xsd:element>

	<xsd:complexType name="TypeType">
		<xsd:simpleContent>
			<xsd:extension base="xsd:string">
				<xsd:attribute name="name" type="xsd:string" use="required"/>
			</xsd:extension>	
		</xsd:simpleContent>
	</xsd:complexType>

	<xsd:complexType name="TypesType">
		<xsd:sequence>
			<xsd:element name="type" type="sp:TypeType" minOccurs="1" maxOccurs="unbounded"/>
		</xsd:sequence>
	</xsd:complexType>

	<!-- An empty type with two attributes from and to -->
	<xsd:complexType name="TypeTranslationType">
		<xsd:attribute name="from" type="xsd:string" use="required"/>
		<xsd:attribute name="to" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:element name="program" type="sp:ProgramType">
		<!-- Input name must be unique  -->
		<xsd:unique name="inputNameUnique">
			<xsd:selector xpath="sp:program/sp:input"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<!-- Parameter name must be unique -->
		<xsd:unique name="parameterNameUnique">
			<xsd:selector xpath="sp:program/sp:parameter"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<!-- Output name must be unique -->
		<xsd:unique name="outputNameUnique">
			<xsd:selector xpath="sp:program/sp:output"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>
	</xsd:element>

	<xsd:complexType name="ProgramType">
		<xsd:sequence>
			<xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/>
			<xsd:element name="input" type="sp:InputType" minOccurs="0" maxOccurs="unbounded"/>
			<xsd:element name="parameter" type="sp:ParameterType" minOccurs="0" maxOccurs="unbounded"/>
			<!-- A program must produce at least one output -->
			<xsd:element name="output" type="sp:OutputType" minOccurs="1" maxOccurs="unbounded"/>
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="group" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="InputType">
		<xsd:sequence>
			<xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/>
			<xsd:element name="alternative-type" type="sp:AlternativeTypeType" 
				minOccurs="0" maxOccurs="unbounded"/>
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="xsd:string" use="required"/>
		<xsd:attribute name="optional" type="xsd:boolean" default="true"/>
	</xsd:complexType>

	<xsd:complexType name="ParameterType" abstract="true">
		<xsd:sequence>
			<xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/>
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="optional" type="xsd:boolean" default="true"/>
	</xsd:complexType>

	<xsd:complexType name="IntegerParameter">
		<xsd:complexContent>
			<xsd:extension base="sp:ParameterType">
				<xsd:attribute name="default" type="xsd:integer" use="optional"/>
			</xsd:extension>
		</xsd:complexContent>
	</xsd:complexType>

	<xsd:complexType name="DoubleParameter">
		<xsd:complexContent>
			<xsd:extension base="sp:ParameterType">
				<xsd:attribute name="default" type="xsd:double" use="optional"/>
			</xsd:extension>
		</xsd:complexContent>
	</xsd:complexType>

	<xsd:complexType name="BooleanParameter">
		<xsd:complexContent>
			<xsd:extension base="sp:ParameterType">
				<xsd:attribute name="default" type="xsd:boolean" use="optional"/>
			</xsd:extension>
		</xsd:complexContent>
	</xsd:complexType>

	<xsd:complexType name="StringParameter">
		<xsd:complexContent>
			<xsd:extension base="sp:ParameterType">
				<xsd:sequence>
					<xsd:element name="choice" type="xsd:string" minOccurs="0" maxOccurs="unbounded"/>
				</xsd:sequence>
				<xsd:attribute name="default" type="xsd:string" use="optional"/>
			</xsd:extension>
		</xsd:complexContent>
	</xsd:complexType>

	<xsd:complexType name="OutputType">
		<xsd:sequence>
			<xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/>
			<xsd:element name="alternative-type" type="sp:AlternativeTypeType" 
				minOccurs="0" maxOccurs="unbounded"/>
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="AlternativeTypeType">
		<xsd:attribute name="name" type="xsd:string" use="required"/>
	</xsd:complexType>
</xsd:schema>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AwfSp%3Faction=edit.html) - [History](AwfSp%3Faction=diff.html) - [Print](AwfSp%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:36 PM</div>

</div>