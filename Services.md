<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Services"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Services.html)
*   [Edit](Services%3Faction=edit.html)
*   [History](Services%3Faction=diff.html)
*   [Print](Services%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Services

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<!-- This file was auto-generated from WSDL -->
<!-- by the Apache Axis2 version: 1.4.1  Built on : Aug 13, 2008 (05:03:35 LKT) -->
<serviceGroup>
    <service name="AbstractWorkflowService">
        <messageReceivers>
            <messageReceiver mep="http://www.w3.org/ns/wsdl/in-only" class="org.tolkin.awf.AbstractWorkflowServiceMessageReceiverInOnly"/>
            <messageReceiver mep="http://www.w3.org/ns/wsdl/in-out" class="org.tolkin.awf.AbstractWorkflowServiceMessageReceiverInOut"/>
        </messageReceivers>
        <parameter name="ServiceClass">org.tolkin.awf.AbstractWorkflowServiceSkeleton</parameter>
        <parameter name="useOriginalwsdl">true</parameter>
        <parameter name="modifyUserWSDLPortAddress">true</parameter>
        <operation name="resubmitWorkflow" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/resubmitWorkflowResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/resubmitWorkflow/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="DataSizeLimitFault">http://tolkin.org/awf/AbstractWorkflowServicePort/resubmitWorkflow/Fault/DataSizeLimitFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/resubmitWorkflow/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/resubmitWorkflow/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
        <operation name="logout" mep="http://www.w3.org/ns/wsdl/in-only" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
        </operation>
        <operation name="getAllWorkflows" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/getAllWorkflowsResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getAllWorkflows/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getAllWorkflows/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getAllWorkflows/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
        <operation name="getActorResult" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/getActorResultResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorResult/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="ItemNotFoundFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorResult/Fault/ItemNotFoundFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorResult/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidStatusFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorResult/Fault/InvalidStatusFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorResult/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
        <operation name="getWorkflowStatus" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/getWorkflowStatusResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getWorkflowStatus/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="ItemNotFoundFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getWorkflowStatus/Fault/ItemNotFoundFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getWorkflowStatus/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getWorkflowStatus/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
        <operation name="deleteWorkflow" mep="http://www.w3.org/ns/wsdl/in-only" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
        </operation>
        <operation name="getActorStatus" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/getActorStatusResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorStatus/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="ItemNotFoundFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorStatus/Fault/ItemNotFoundFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorStatus/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getActorStatus/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
        <operation name="login" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/loginResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/login/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/login/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/login/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
        <operation name="stopWorkflow" mep="http://www.w3.org/ns/wsdl/in-only" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
        </operation>
        <operation name="getSupportedPrograms" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/getSupportedProgramsResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getSupportedPrograms/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getSupportedPrograms/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/getSupportedPrograms/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
        <operation name="submitWorkflow" mep="http://www.w3.org/ns/wsdl/in-out" namespace="http://tolkin.org/awf">
            <actionMapping>\"\"</actionMapping>
            <outputActionMapping>http://tolkin.org/awf/AbstractWorkflowServicePort/submitWorkflowResponse</outputActionMapping>
            <faultActionMapping faultName="InternalServerFault">http://tolkin.org/awf/AbstractWorkflowServicePort/submitWorkflow/Fault/InternalServerFault</faultActionMapping>
            <faultActionMapping faultName="DataSizeLimitFault">http://tolkin.org/awf/AbstractWorkflowServicePort/submitWorkflow/Fault/DataSizeLimitFault</faultActionMapping>
            <faultActionMapping faultName="AuthorizationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/submitWorkflow/Fault/AuthorizationFault</faultActionMapping>
            <faultActionMapping faultName="ParseFault">http://tolkin.org/awf/AbstractWorkflowServicePort/submitWorkflow/Fault/ParseFault</faultActionMapping>
            <faultActionMapping faultName="WorkflowValidationFault">http://tolkin.org/awf/AbstractWorkflowServicePort/submitWorkflow/Fault/WorkflowValidationFault</faultActionMapping>
            <faultActionMapping faultName="InvalidArgumentFault">http://tolkin.org/awf/AbstractWorkflowServicePort/submitWorkflow/Fault/InvalidArgumentFault</faultActionMapping>
        </operation>
    </service>
</serviceGroup>

</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Services%3Faction=edit.html) - [History](Services%3Faction=diff.html) - [Print](Services%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:36 PM</div>

</div>