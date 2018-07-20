<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AbstractWorkflowServiceMessageReceiverInOnly"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AbstractWorkflowServiceMessageReceiverInOnly.html)
*   [Edit](AbstractWorkflowServiceMessageReceiverInOnly%3Faction=edit.html)
*   [History](AbstractWorkflowServiceMessageReceiverInOnly%3Faction=diff.html)
*   [Print](AbstractWorkflowServiceMessageReceiverInOnly%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AbstractWorkflowServiceMessageReceiverInOnly

</div>

<div id="wikitext">

<pre class="brush: java">/**
 * AbstractWorkflowServiceMessageReceiverInOnly.java
 *
 * This file was auto-generated from WSDL
 * by the Apache Axis2 version: 1.4.1  Built on : Aug 13, 2008 (05:03:35 LKT)
 */
        package org.tolkin.awf;

        /**
        *  AbstractWorkflowServiceMessageReceiverInOnly message receiver
        */

        public class AbstractWorkflowServiceMessageReceiverInOnly extends org.apache.axis2.receivers.AbstractInMessageReceiver{

        public void invokeBusinessLogic(org.apache.axis2.context.MessageContext inMessage) throws org.apache.axis2.AxisFault{

        try {

        // get the implementation class for the Web Service
        Object obj = getTheImplementationObject(inMessage);

        AbstractWorkflowServiceSkeleton skel = (AbstractWorkflowServiceSkeleton)obj;
        //Out Envelop
        org.apache.axiom.soap.SOAPEnvelope envelope = null;
        //Find the axisOperation that has been set by the Dispatch phase.
        org.apache.axis2.description.AxisOperation op = inMessage.getOperationContext().getAxisOperation();
        if (op == null) {
        throw new org.apache.axis2.AxisFault("Operation is not located, if this is doclit style the SOAP-ACTION should specified via the SOAP Action to use the RawXMLProvider");
        }

        java.lang.String methodName;
        if((op.getName() != null) && ((methodName = org.apache.axis2.util.JavaUtils.xmlNameToJava(op.getName().getLocalPart())) != null)){

            if("logout".equals(methodName)){

            org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement)fromOM(
                                                        inMessage.getEnvelope().getBody().getFirstElement(),
                                                        org.apache.axiom.om.OMElement.class,
                                                        getEnvelopeNamespaces(inMessage.getEnvelope()));

                                                     skel.logout(wrappedParam);
                                                } else 
            if("deleteWorkflow".equals(methodName)){

            org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement)fromOM(
                                                        inMessage.getEnvelope().getBody().getFirstElement(),
                                                        org.apache.axiom.om.OMElement.class,
                                                        getEnvelopeNamespaces(inMessage.getEnvelope()));

                                                     skel.deleteWorkflow(wrappedParam);
                                                } else 
            if("stopWorkflow".equals(methodName)){

            org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement)fromOM(
                                                        inMessage.getEnvelope().getBody().getFirstElement(),
                                                        org.apache.axiom.om.OMElement.class,
                                                        getEnvelopeNamespaces(inMessage.getEnvelope()));

                                                     skel.stopWorkflow(wrappedParam);

                } else {
                  throw new java.lang.RuntimeException("method not found");
                }

        }
        } catch (java.lang.Exception e) {
        throw org.apache.axis2.AxisFault.makeFault(e);
        }
        }

        //
        private  org.apache.axiom.om.OMElement fromOM(
        org.apache.axiom.om.OMElement param,
        java.lang.Class type,
        java.util.Map extraNamespaces) throws org.apache.axis2.AxisFault {
        return param;
        }

        private  org.apache.axiom.om.OMElement  toOM(org.apache.axiom.om.OMElement param, boolean optimizeContent) throws org.apache.axis2.AxisFault {
        return param;
        }

        private org.apache.axiom.soap.SOAPEnvelope toEnvelope(org.apache.axiom.soap.SOAPFactory factory, org.apache.axiom.om.OMElement param, boolean optimizeContent)
        throws org.apache.axis2.AxisFault {
        org.apache.axiom.soap.SOAPEnvelope envelope = factory.getDefaultEnvelope();
        envelope.getBody().addChild(param);
        return envelope;
        }

        /**
        *  get the default envelope
        */
        private org.apache.axiom.soap.SOAPEnvelope toEnvelope(org.apache.axiom.soap.SOAPFactory factory)
        throws org.apache.axis2.AxisFault {
        return factory.getDefaultEnvelope();
        }

        /**
        *  A utility method that copies the namepaces from the SOAPEnvelope
        */
        private java.util.Map getEnvelopeNamespaces(org.apache.axiom.soap.SOAPEnvelope env){
        java.util.Map returnMap = new java.util.HashMap();
        java.util.Iterator namespaceIterator = env.getAllDeclaredNamespaces();
        while (namespaceIterator.hasNext()) {
        org.apache.axiom.om.OMNamespace ns = (org.apache.axiom.om.OMNamespace) namespaceIterator.next();
        returnMap.put(ns.getPrefix(),ns.getNamespaceURI());
        }
        return returnMap;
        }

        }//end of class
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AbstractWorkflowServiceMessageReceiverInOnly%3Faction=edit.html) - [History](AbstractWorkflowServiceMessageReceiverInOnly%3Faction=diff.html) - [Print](AbstractWorkflowServiceMessageReceiverInOnly%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:20 PM</div>

</div>