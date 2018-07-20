<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AbstractWorkflowService"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AbstractWorkflowService.html)
*   [Edit](AbstractWorkflowService%3Faction=edit.html)
*   [History](AbstractWorkflowService%3Faction=diff.html)
*   [Print](AbstractWorkflowService%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AbstractWorkflowService

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<wsdl:definitions name="AbstractWorkflowService" targetNamespace="http://tolkin.org/awf" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:awf="http://tolkin.org/awf" xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/" xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/" xmlns:faults="http://tolkin.org/awf/faults" xmlns="http://schemas.xmlsoap.org/wsdl/">
<wsdl:documentation>
  	<p>The Abstract Workflow Web Service provides an interface for users 
	to submit and manage their abstract workflows.</p>
  </wsdl:documentation>
  <wsdl:types>
    <xsd:schema elementFormDefault="qualified" targetNamespace="http://tolkin.org/awf">
		<xsd:import namespace="http://tolkin.org/awf/faults" schemaLocation="awf_exceptions.xsd"/>
		<xsd:include schemaLocation="awf_messages.xsd"/>
	</xsd:schema>
  </wsdl:types>
  <wsdl:message name="DataSizeLimitFault">
    <wsdl:part name="parameters" element="faults:DataSizeLimitFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="WorkflowValidationFault">
    <wsdl:part name="parameters" element="faults:WorkflowValidationFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getSupportedProgramsResponse">
    <wsdl:part name="parameters" element="awf:getSupportedProgramsResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="login">
    <wsdl:part name="parameters" element="awf:login">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getActorResult">
    <wsdl:part name="parameters" element="awf:getActorResult">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getActorStatus">
    <wsdl:part name="parameters" element="awf:getActorStatus">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="submitWorkflow">
    <wsdl:part name="parameters" element="awf:submitWorkflow">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="ItemNotFoundFault">
    <wsdl:part name="parameters" element="faults:ItemNotFoundFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="InvalidStatusFault">
    <wsdl:part name="parameters" element="faults:InvalidStatusFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="logout">
    <wsdl:part name="parameters" element="awf:logout">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getWorkflowStatus">
    <wsdl:part name="parameters" element="awf:getWorkflowStatus">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="loginResponse">
    <wsdl:part name="parameters" element="awf:loginResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getAllWorkflows">
    <wsdl:part name="parameters" element="awf:getAllWorkflows">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getSupportedPrograms">
    <wsdl:part name="parameters" element="awf:getSupportedPrograms">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="resubmitWorkflow">
    <wsdl:part name="parameters" element="awf:resubmitWorkflow">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getActorResultResponse">
    <wsdl:part name="parameters" element="awf:getActorResultResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getWorkflowStatusResponse">
    <wsdl:part name="parameters" element="awf:getWorkflowStatusResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getAllWorkflowsResponse">
    <wsdl:part name="parameters" element="awf:getAllWorkflowsResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="getActorStatusResponse">
    <wsdl:part name="parameters" element="awf:getActorStatusResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="resubmitWorkflowResponse">
    <wsdl:part name="parameters" element="awf:resubmitWorkflowResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="submitWorkflowResponse">
    <wsdl:part name="parameters" element="awf:submitWorkflowResponse">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="InvalidArgumentFault">
    <wsdl:part name="parameters" element="faults:InvalidArgumentFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="InternalServerFault">
    <wsdl:part name="parameters" element="faults:InternalServerFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="AuthorizationFault">
    <wsdl:part name="parameters" element="faults:AuthorizationFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="ParseFault">
    <wsdl:part name="parameters" element="faults:ParseFault">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="deleteWorkflow">
    <wsdl:part name="parameters" element="awf:deleteWorkflow">
    </wsdl:part>
  </wsdl:message>
  <wsdl:message name="stopWorkflow">
    <wsdl:part name="parameters" element="awf:stopWorkflow">
    </wsdl:part>
  </wsdl:message>
  <wsdl:portType name="AbstractWorkflowServicePort">
    <wsdl:operation name="login">
<wsdl:documentation>User login.</wsdl:documentation>
      <wsdl:input message="awf:login">
    </wsdl:input>
      <wsdl:output message="awf:loginResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="logout">
<wsdl:documentation>User logout.</wsdl:documentation>
      <wsdl:input message="awf:logout">
    </wsdl:input>
    </wsdl:operation>
    <wsdl:operation name="getSupportedPrograms">
<wsdl:documentation>Require the list of all supported programs.</wsdl:documentation>
      <wsdl:input message="awf:getSupportedPrograms">
    </wsdl:input>
      <wsdl:output message="awf:getSupportedProgramsResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="submitWorkflow">
<wsdl:documentation>Submit an abstract workflow.</wsdl:documentation>
      <wsdl:input message="awf:submitWorkflow">
    </wsdl:input>
      <wsdl:output message="awf:submitWorkflowResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="DataSizeLimitFault" message="awf:DataSizeLimitFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="ParseFault" message="awf:ParseFault">
    </wsdl:fault>
      <wsdl:fault name="WorkflowValidationFault" message="awf:WorkflowValidationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="resubmitWorkflow">
<wsdl:documentation>Resubmit an abstract workflow with different input.</wsdl:documentation>
      <wsdl:input message="awf:resubmitWorkflow">
    </wsdl:input>
      <wsdl:output message="awf:resubmitWorkflowResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="DataSizeLimitFault" message="awf:DataSizeLimitFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    <wsdl:fault name="WorkflowValidationFault" message="awf:WorkflowValidationFault"/>
    </wsdl:operation>
    <wsdl:operation name="getAllWorkflows">
<wsdl:documentation>Return all abstract workflows submitted by the user.</wsdl:documentation>
      <wsdl:input message="awf:getAllWorkflows">
    </wsdl:input>
      <wsdl:output message="awf:getAllWorkflowsResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="getWorkflowStatus">
<wsdl:documentation>Return status of an abstract workflow.</wsdl:documentation>
      <wsdl:input message="awf:getWorkflowStatus">
    </wsdl:input>
      <wsdl:output message="awf:getWorkflowStatusResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="ItemNotFoundFault" message="awf:ItemNotFoundFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="getActorStatus">
<wsdl:documentation>Return status of an actor in an abstract workflow.</wsdl:documentation>
      <wsdl:input message="awf:getActorStatus">
    </wsdl:input>
      <wsdl:output message="awf:getActorStatusResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="ItemNotFoundFault" message="awf:ItemNotFoundFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="getActorResult">
<wsdl:documentation>Return result of a finished actor.</wsdl:documentation>
      <wsdl:input message="awf:getActorResult">
    </wsdl:input>
      <wsdl:output message="awf:getActorResultResponse">
    </wsdl:output>
      <wsdl:fault name="InternalServerFault" message="awf:InternalServerFault">
    </wsdl:fault>
      <wsdl:fault name="ItemNotFoundFault" message="awf:ItemNotFoundFault">
    </wsdl:fault>
      <wsdl:fault name="AuthorizationFault" message="awf:AuthorizationFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidStatusFault" message="awf:InvalidStatusFault">
    </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault" message="awf:InvalidArgumentFault">
    </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="stopWorkflow">
<wsdl:documentation>Stop the execution of an abstract workflow.</wsdl:documentation>
      <wsdl:input message="awf:stopWorkflow">
    </wsdl:input>
    </wsdl:operation>
    <wsdl:operation name="deleteWorkflow">
<wsdl:documentation>Delete an abstract workflow. This operation in unrecoverable.
      </wsdl:documentation>
      <wsdl:input message="awf:deleteWorkflow">
    </wsdl:input>
    </wsdl:operation>
  </wsdl:portType>
  <wsdl:binding name="AbstractWorkflowServicePort" type="awf:AbstractWorkflowServicePort">
    <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    <wsdl:operation name="login">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="logout">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
    </wsdl:operation>
    <wsdl:operation name="getSupportedPrograms">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="submitWorkflow">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="DataSizeLimitFault">
        <soap:fault name="DataSizeLimitFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="ParseFault">
        <soap:fault name="ParseFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="WorkflowValidationFault">
        <soap:fault name="WorkflowValidationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="resubmitWorkflow">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="DataSizeLimitFault">
        <soap:fault name="DataSizeLimitFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="getAllWorkflows">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="getWorkflowStatus">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="ItemNotFoundFault">
        <soap:fault name="ItemNotFoundFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="getActorStatus">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="ItemNotFoundFault">
        <soap:fault name="ItemNotFoundFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="getActorResult">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
      <wsdl:fault name="InternalServerFault">
        <soap:fault name="InternalServerFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="ItemNotFoundFault">
        <soap:fault name="ItemNotFoundFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="AuthorizationFault">
        <soap:fault name="AuthorizationFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidStatusFault">
        <soap:fault name="InvalidStatusFault" use="literal"/>
      </wsdl:fault>
      <wsdl:fault name="InvalidArgumentFault">
        <soap:fault name="InvalidArgumentFault" use="literal"/>
      </wsdl:fault>
    </wsdl:operation>
    <wsdl:operation name="stopWorkflow">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
    </wsdl:operation>
    <wsdl:operation name="deleteWorkflow">
      <soap:operation soapAction="" style="document"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
    </wsdl:operation>
  </wsdl:binding>
  <wsdl:service name="AbstractWorkflowService">
    <wsdl:port name="AbstractWorkflowServicePort" binding="awf:AbstractWorkflowServicePort">
      <soap:address location="http://localhost:8080/axis2/services/awf"/>
    </wsdl:port>
  </wsdl:service>
</wsdl:definitions>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AbstractWorkflowService%3Faction=edit.html) - [History](AbstractWorkflowService%3Faction=diff.html) - [Print](AbstractWorkflowService%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:32 PM</div>

</div>