<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AbstractWorkflowServiceMessageReceiverInOut"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AbstractWorkflowServiceMessageReceiverInOut.html)
*   [Edit](AbstractWorkflowServiceMessageReceiverInOut%3Faction=edit.html)
*   [History](AbstractWorkflowServiceMessageReceiverInOut%3Faction=diff.html)
*   [Print](AbstractWorkflowServiceMessageReceiverInOut%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AbstractWorkflowServiceMessageReceiverInOut

</div>

<div id="wikitext">

<pre class="brush: java"> 
/**
 * AbstractWorkflowServiceMessageReceiverInOut.java
 *
 * This file was auto-generated from WSDL
 * by the Apache Axis2 version: 1.4.1  Built on : Aug 13, 2008 (05:03:35 LKT)
 */
package org.tolkin.awf;

/**
 * AbstractWorkflowServiceMessageReceiverInOut message receiver
 */

public class AbstractWorkflowServiceMessageReceiverInOut extends
		org.apache.axis2.receivers.AbstractInOutMessageReceiver {

	public void invokeBusinessLogic(
			org.apache.axis2.context.MessageContext msgContext,
			org.apache.axis2.context.MessageContext newMsgContext)
			throws org.apache.axis2.AxisFault {

		try {
			// get the implementation class for the Web Service
			Object obj = getTheImplementationObject(msgContext);

			AbstractWorkflowServiceSkeleton skel = (AbstractWorkflowServiceSkeleton) obj;
			// Out Envelop
			org.apache.axiom.soap.SOAPEnvelope envelope = null;
			// Find the axisOperation that has been set by the Dispatch phase.
			org.apache.axis2.description.AxisOperation op = msgContext
					.getOperationContext().getAxisOperation();
			if (op == null) {
				throw new org.apache.axis2.AxisFault(
						"Operation is not located, if this is doclit style the SOAP-ACTION should specified via the SOAP Action to use the RawXMLProvider");
			}

			java.lang.String methodName;
			if ((op.getName() != null)
					&& ((methodName = org.apache.axis2.util.JavaUtils
							.xmlNameToJava(op.getName().getLocalPart())) != null)) {
				if ("resubmitWorkflow".equals(methodName)) {
					org.apache.axiom.om.OMElement resubmitWorkflowResponse23 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					resubmitWorkflowResponse23 = skel.resubmitWorkflow(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							resubmitWorkflowResponse23, false);
				} else if ("getAllWorkflows".equals(methodName)) {
					org.apache.axiom.om.OMElement getAllWorkflowsResponse25 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					getAllWorkflowsResponse25 = skel.getAllWorkflows(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							getAllWorkflowsResponse25, false);
				} else if ("getActorResult".equals(methodName)) {

					org.apache.axiom.om.OMElement getActorResultResponse27 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					getActorResultResponse27 = skel.getActorResult(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							getActorResultResponse27, false);
				} else if ("getWorkflowStatus".equals(methodName)) {

					org.apache.axiom.om.OMElement getWorkflowStatusResponse29 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					getWorkflowStatusResponse29 = skel.getWorkflowStatus(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							getWorkflowStatusResponse29, false);
				} else if ("getActorStatus".equals(methodName)) {

					org.apache.axiom.om.OMElement getActorStatusResponse31 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					getActorStatusResponse31 = skel.getActorStatus(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							getActorStatusResponse31, false);
				} else if ("login".equals(methodName)) {

					org.apache.axiom.om.OMElement loginResponse33 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					loginResponse33 = skel.login(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							loginResponse33, false);
				} else if ("getSupportedPrograms".equals(methodName)) {

					org.apache.axiom.om.OMElement getSupportedProgramsResponse35 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					getSupportedProgramsResponse35 = skel.getSupportedPrograms(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							getSupportedProgramsResponse35, false);
				} else if ("submitWorkflow".equals(methodName)) {

					org.apache.axiom.om.OMElement submitWorkflowResponse37 = null;
					org.apache.axiom.om.OMElement wrappedParam = (org.apache.axiom.om.OMElement) fromOM(
							msgContext.getEnvelope().getBody()
									.getFirstElement(),
							org.apache.axiom.om.OMElement.class,
							getEnvelopeNamespaces(msgContext.getEnvelope()));

					submitWorkflowResponse37 = skel.submitWorkflow(wrappedParam);

					envelope = toEnvelope(getSOAPFactory(msgContext),
							submitWorkflowResponse37, false);

				} else {
					throw new java.lang.RuntimeException("method not found");
				}

				newMsgContext.setEnvelope(envelope);
			}
		} catch (InternalServerFault e) {
			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"InternalServerFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		} catch (ItemNotFoundFault e) {

			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"ItemNotFoundFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		} catch (DataSizeLimitFault e) {
			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"DataSizeLimitFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		} catch (ParseFault e) {
			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"ParseFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		} catch (AuthorizationFault e) {
			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"AuthorizationFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		} catch (InvalidStatusFault e) {
			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"InvalidStatusFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		} catch (WorkflowValidationFault e) {
			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"WorkflowValidationFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		} catch (InvalidArgumentFault e) {
			msgContext.setProperty(org.apache.axis2.Constants.FAULT_NAME,
					"InvalidArgumentFault");
			org.apache.axis2.AxisFault f = createAxisFault(e);
			if (e.getFaultMessage() != null) {
				f.setDetail(toOM(e.getFaultMessage(), false));
			}
			throw f;
		}

		catch (java.lang.Exception e) {
			throw org.apache.axis2.AxisFault.makeFault(e);
		}
	}

	//
	private org.apache.axiom.om.OMElement fromOM(
			org.apache.axiom.om.OMElement param, java.lang.Class type,
			java.util.Map extraNamespaces) throws org.apache.axis2.AxisFault {
		return param;
	}

	private org.apache.axiom.om.OMElement toOM(
			org.apache.axiom.om.OMElement param, boolean optimizeContent)
			throws org.apache.axis2.AxisFault {
		return param;
	}

	private org.apache.axiom.soap.SOAPEnvelope toEnvelope(
			org.apache.axiom.soap.SOAPFactory factory,
			org.apache.axiom.om.OMElement param, boolean optimizeContent)
			throws org.apache.axis2.AxisFault {
		org.apache.axiom.soap.SOAPEnvelope envelope = factory
				.getDefaultEnvelope();
		envelope.getBody().addChild(param);
		return envelope;
	}

	/**
	 * get the default envelope
	 */
	private org.apache.axiom.soap.SOAPEnvelope toEnvelope(
			org.apache.axiom.soap.SOAPFactory factory)
			throws org.apache.axis2.AxisFault {
		return factory.getDefaultEnvelope();
	}

	/**
	 * A utility method that copies the namepaces from the SOAPEnvelope
	 */
	private java.util.Map getEnvelopeNamespaces(
			org.apache.axiom.soap.SOAPEnvelope env) {
		java.util.Map returnMap = new java.util.HashMap();
		java.util.Iterator namespaceIterator = env.getAllDeclaredNamespaces();
		while (namespaceIterator.hasNext()) {
			org.apache.axiom.om.OMNamespace ns = (org.apache.axiom.om.OMNamespace) namespaceIterator
					.next();
			returnMap.put(ns.getPrefix(), ns.getNamespaceURI());
		}
		return returnMap;
	}

	private org.apache.axis2.AxisFault createAxisFault(java.lang.Exception e) {
		org.apache.axis2.AxisFault f;
		Throwable cause = e.getCause();
		if (cause != null) {
			f = new org.apache.axis2.AxisFault(e.getMessage(), cause);
		} else {
			f = new org.apache.axis2.AxisFault(e.getMessage());
		}

		return f;
	}

}// end of class

</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AbstractWorkflowServiceMessageReceiverInOut%3Faction=edit.html) - [History](AbstractWorkflowServiceMessageReceiverInOut%3Faction=diff.html) - [Print](AbstractWorkflowServiceMessageReceiverInOut%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:25 PM</div>

</div>