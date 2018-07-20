<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AwfExceptions"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AwfExceptions.html)
*   [Edit](AwfExceptions%3Faction=edit.html)
*   [History](AwfExceptions%3Faction=diff.html)
*   [Print](AwfExceptions%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AwfExceptions

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.w3.org/2001/XMLSchema" xmlns:faults="http://tolkin.org/awf/faults" attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="http://tolkin.org/awf/faults">
    <xsd:element name="AuthorizationFault" type="faults:AuthorizationFault"/>
    <xsd:element name="InternalServerFault" type="faults:InternalServerFault"/>
    <xsd:element name="InvalidArgumentFault" type="faults:InvalidArgumentFault"/>
    <xsd:element name="ParseFault" type="faults:ParseFault"/>
    <xsd:element name="WorkflowValidationFault" type="faults:WorkflowValidationFault"/>
    <xsd:element name="DataSizeLimitFault" type="faults:DataSizeLimitFault"/>
    <xsd:element name="ItemNotFoundFault" type="faults:ItemNotFoundFault"/>
    <xsd:element name="InvalidStatusFault" type="faults:InvalidStatusFault"/>
    <xsd:complexType name="Argument">
        <xsd:sequence>
            <xsd:element name="name" type="string"/>
            <xsd:element name="value" type="string"/>
        </xsd:sequence>
    </xsd:complexType>
    <xsd:complexType name="ArrayOfArgument">
        <xsd:sequence>
            <xsd:element maxOccurs="unbounded" minOccurs="0" name="argument" type="faults:Argument"/>
        </xsd:sequence>
    </xsd:complexType>
    <xsd:complexType name="AuthorizationFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="token" type="string"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="InternalServerFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence/>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="InvalidArgumentFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="arguments" type="faults:ArrayOfArgument"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="ParseFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence/>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="WorkflowValidationFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence/>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="DataSizeLimitFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="sizeLimit" type="int"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="ItemNotFoundFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="arguments" type="faults:ArrayOfArgument"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="InvalidStatusFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="status" type="string"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="TolkinFault">
        <xsd:sequence>
            <xsd:element name="errorCode" type="string"/>
            <xsd:element name="errorMessage" type="string"/>
            <xsd:element name="timestamp" type="dateTime"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:schema>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AwfExceptions%3Faction=edit.html) - [History](AwfExceptions%3Faction=diff.html) - [Print](AwfExceptions%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:33 PM</div>

</div>