<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.AbstractWorkflowServiceSkeleton"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](AbstractWorkflowServiceSkeleton.html)
*   [Edit](AbstractWorkflowServiceSkeleton%3Faction=edit.html)
*   [History](AbstractWorkflowServiceSkeleton%3Faction=diff.html)
*   [Print](AbstractWorkflowServiceSkeleton%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# AbstractWorkflowServiceSkeleton

</div>

<div id="wikitext">

<pre class="brush: java"> 
/**
 * AbstractWorkflowServiceSkeleton.java
 *
 * This file was auto-generated from WSDL
 * by the Apache Axis2 version: 1.4.1  Built on : Aug 13, 2008 (05:03:35 LKT)
 */
package org.tolkin.awf;

import java.io.File;
import java.io.FileInputStream;
import java.io.StringReader;
import java.io.StringWriter;
import java.util.List;
import java.util.ListIterator;
import java.util.Date;
import java.util.UUID;
import java.util.Properties;

import javax.xml.XMLConstants;
import javax.xml.namespace.QName;
import javax.xml.validation.SchemaFactory;
import javax.xml.validation.Validator;
import javax.xml.transform.Result;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;

import org.w3c.dom.Document;

import org.apache.axiom.om.OMAbstractFactory;
import org.apache.axiom.om.OMElement;
import org.apache.axiom.om.OMFactory;
import org.apache.axiom.om.OMNamespace;
import org.apache.axis2.AxisFault;
import org.apache.axis2.util.XMLUtils;

import org.apache.log4j.Logger;

import org.hibernate.Query;
import org.hibernate.Session;
import org.hibernate.Transaction;
import org.hibernate.criterion.Restrictions;
import org.xml.sax.SAXException;
import org.xml.sax.InputSource;
import org.apache.axis2.context.MessageContext;
import org.apache.axis2.context.OperationContext;
import org.apache.axis2.wsdl.WSDLConstants;

import edu.ufl.flmnh.*;
import edu.ufl.flmnh.db.*;

/**
 * AbstractWorkflowServiceSkeleton java skeleton for the axisService
 */
public class AbstractWorkflowServiceSkeleton {

	private static Logger log;
	private static OMFactory fac = OMAbstractFactory.getOMFactory();
	private static String AWFNamespaceURI = "http://tolkin.org/awf";
	private static OMNamespace awfNS = fac.createOMNamespace(
			"http://tolkin.org/awf", "awf");
	private static OMNamespace typeNS = fac.createOMNamespace(
			"http://tolkin.org/awf/types", "tp");
	private static long TOKEN_LIFE_TIME = 4*60*60*1000; //4 hours for a token.
	private static Validator messageValidator;
	private static DocumentBuilder documentBuilder;
	private static WorkflowManager manager = WorkflowManager.getInstance();
	private static Document serviceDescription;
	/* The service description document is in-memory buffered. */
	private static String sdString;

	static {
		log = Logger.getLogger(AbstractWorkflowServiceSkeleton.class);

		Properties props = new Properties();
		try {
			props.load(new FileInputStream("/path/to/tolkinws.properties"));
		} catch (Exception e) {
			log.error("Can't find TOLKIN property file.");
			throw new ExceptionInInitializerError(e);
		}

		String schemaLocation = props.getProperty("schemaLocation");
		if(schemaLocation == null) {
			log.error("Can't find directory for XML Schema files.");
			throw new ExceptionInInitializerError("Can't find XML Schema files");
		}

		//Note: JAXP parser is used in the following, which is said to be buggy (I 
		//DO find some bugs when validating sp.xml, value of attribute xsi:type
		//can't be specified as sp:BooleanParameter). We should switch to use Xerces by 
		//using org.apache.xerces.jaxp.validation.XMLSchemaFactory later.
		SchemaFactory sf = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);
		File messageSchemaFile = new File(schemaLocation + File.separator +
				"awf_messages.xsd");
		File spSchemaFile = new File(schemaLocation + File.separator + 
				"awf_sp.xsd");
		Validator spValidator = null;
		try {
			messageValidator = sf.newSchema(messageSchemaFile).newValidator();
			spValidator = sf.newSchema(spSchemaFile).newValidator();
		} catch (SAXException e) {
			log.error("Can't read and parse XML schema file for web service " +
					"messages or service providers.");
			throw new ExceptionInInitializerError(e);
		}

		DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
		File spFile = new File(schemaLocation + File.separator + "sp.xml");
		try {
			documentBuilder = dbf.newDocumentBuilder();
			serviceDescription = documentBuilder.parse(spFile);
			DOMSource source = new DOMSource(serviceDescription);
			spValidator.validate(source);
			StringWriter writer = new StringWriter();
			Result result = new StreamResult(writer);
			TransformerFactory.newInstance().newTransformer().transform(
					source , result);
			sdString = writer.getBuffer().toString();
		} catch (Exception e) {
			log.error("Can't read, parse or transform the service " +
					"description document.");
			throw new ExceptionInInitializerError(e);
		}
	}

	/**
	 * Auto generated method signature. 
	 * Resubmit an abstract workflow with different input.
	 * 
	 * @param element
	 * @throws InternalServerFault:
	 * @throws DataSizeLimitFault:
	 * @throws AuthorizationFault:
	 * @throws InvalidArgumentFault:
	 */

	public OMElement resubmitWorkflow(OMElement element)
			throws InternalServerFault, DataSizeLimitFault, AuthorizationFault,
			InvalidArgumentFault, WorkflowValidationFault {
		element.build();
		element.detach();
		validateMessage(element , "resubmitWorkflow");

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		OMElement wfIdElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "existingWorkflowId"));

		if(tokenElement == null || tokenElement.getText() == null 
				|| wfIdElement == null || wfIdElement.getText() == null) {
			log.info("Invalid attempt to call resubmitWorkflow " +
					"with empty token or workflow id.");
			throw new InvalidArgumentFault(
					"Token and workflow id cannot be empty.");
		}

		String user = validateToken(tokenElement.getText() , 
			"resubmitWorkflow");
		long wfId = parseId(wfIdElement.getText());
		Workflow dupWf = null;

		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();
			List workflows = session
				.createCriteria(Workflow.class)
				.add(Restrictions.eq("id" , new Long(wfId)))
				.list();
			if(workflows.size() == 0) {
				throw new InvalidArgumentFault("A workflow with id " + 
						Long.toString(wfId) + " doesn't exist.");
			}

			Workflow wf = (Workflow)workflows.get(0);
			if(!wf.getOwner().equals(user)) {
				log.info("User " + user + " attempts to access workflow " +
						Long.toString(wfId) + " that doesn't belong to her.");
				throw new AuthorizationFault("User " + user + 
						" doesn't own the workflow with id " + 
						Long.toString(wfId) + ".");
			}

			dupWf = manager.duplicateWorkflow(wf, session , 
					MessageContext.getCurrentMessageContext());
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null)
				transaction.rollback();
			log.error("Database failed when accessing workflows table.");
			throw new InternalServerFault(
					"Server fault. Please access later.");
		}

		/*
		 * Run the just duplicated workflow asynchronously. See comments of this
		 * method and the same invocation in the submitWorkflow method.
		 */
		manager.runKeplerWorkflow(dupWf.getId());

		//Construct the return message.
		OMElement response = fac.createOMElement(
				"resubmitWorkflowResponse" , awfNS);
		OMElement idElement = fac.createOMElement(
				"workflowId" , awfNS);
		idElement.addChild(fac.createOMText(idElement , 
				Long.toString(dupWf.getId())));
		response.addChild(idElement);
		return response;
	}

	/**
	 * Auto generated method signature. 
	 * User logout.
	 * 
	 * @param element
	 */
	public void logout(OMElement element) {
		element.build();
		element.detach();
		try { 
			validateMessage(element , "logout"); 
		} catch(Exception e) {
			/* Eat the exception and return. */
			return; 
		}

		OMElement tokenElement =  element.getFirstElement();
		// Token need not be validated here because it is to be expired soon.
		String token = tokenElement.getText();

		/* Remove this web service session from the database. */
		Transaction transaction = null;
		Session session = null;
		int row = 0;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();
			Query q = session.createQuery(
					"DELETE FROM WebServiceSession WHERE token = :token");
			q.setString("token", token);
			row = q.executeUpdate();
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null) 
				transaction.rollback();
			log.error("Database failed when trying to log out session " 
					+ token + ".");
			return;
		}

		if(row == 0)
			log.info("Attempt to log out with an nonexisting token " 
					+ token + ".");
	}

	/**
	 * Auto generated method signature. 
	 * Return all abstract workflows submitted by the user.
	 * 
	 * @param element
	 * @throws InternalServerFault:
	 * @throws AuthorizationFault:
	 * @throws InvalidArgumentFault:
	 */
	public OMElement getAllWorkflows(OMElement element)
			throws InternalServerFault, AuthorizationFault,
			InvalidArgumentFault {
		element.build();
		element.detach();

		validateMessage(element , "getAllWorkflows");

		// The following checking might not be necessary, but it is 
		// added as a defensive programming measure (the same applies to 
		// similar checking in all these web service methods).
		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		if(tokenElement == null || tokenElement.getText() == null) {
			log.info("Invalid attempt to call getAllWorkflows " +
					"with empty token.");
			throw new InvalidArgumentFault("Token cannot be empty.");
		}

		String user = validateToken(tokenElement.getText() , "getAllWorkflows");
		@SuppressWarnings("unchecked")
		List workflows = null;
		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();
			workflows = session
				.createCriteria(Workflow.class)
				.add(Restrictions.eq("owner" , user))
				.list();
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null)
				transaction.rollback();
			log.error("Database failed when accessing workflows table.");
			throw new InternalServerFault(
					"Server fault. Please access later.");
		}

		//Construct the return message.
		OMElement response = fac.createOMElement(
				"getAllWorkflowsResponse" , awfNS);
		OMElement idsElement = fac.createOMElement(
				"idOfAllWorkflows" , awfNS);
		for(ListIterator li = workflows.listIterator() ; li.hasNext() ; ) {
			Workflow wf = (Workflow)li.next();
			OMElement itemElement = fac.createOMElement("item" , typeNS);
			itemElement.addChild(fac.createOMText(
				itemElement, Long.toString(wf.getId())));
			idsElement.addChild(itemElement);
		}
		response.addChild(idsElement);
		return response;
	}

	/**
	 * Auto generated method signature. 
	 * Return result of a finished actor.
	 * 
	 * @param element
	 * @throws InternalServerFault:
	 * @throws ItemNotFoundFault:
	 * @throws AuthorizationFault:
	 * @throws InvalidStatusFault:
	 * @throws InvalidArgumentFault:
	 */

	public OMElement getActorResult(OMElement element)
			throws InternalServerFault, ItemNotFoundFault, AuthorizationFault,
			InvalidStatusFault, InvalidArgumentFault {
		element.build();
		element.detach();
		validateMessage(element , "getActorResult");

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		OMElement workflowIdElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "workflowId"));
		OMElement actorNameElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "actorName"));

		if(tokenElement == null || 
				tokenElement.getText() == null ||
				workflowIdElement == null || 
				workflowIdElement.getText() == null ||
				actorNameElement == null ||
				actorNameElement.getText() == null) {
			log.info("Invalid attempt to call getActorResult " +
					"with empty token, workflow id or actor name.");
			throw new InvalidArgumentFault(
					"Token, workflow id and actor name cannot be empty.");
		}

		String user = validateToken(tokenElement.getText() , "getActorResult");
		long wfId = parseId(workflowIdElement.getText());
		Workflow wf = null;
		Actor actor = null;

		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();

			@SuppressWarnings("unchecked")
			List workflows = session
				.createCriteria(Workflow.class)
				.add(Restrictions.eq("id" , new Long(wfId)))
				.list();
			if(workflows.size() == 0) {
				throw new ItemNotFoundFault("Workflow with id " + 
						Long.toString(wfId) + " does not exist.");
			}

			// Check if the user owns this workflow.
			wf = (Workflow)workflows.get(0);
			if(!wf.getOwner().equals(user)) {
				log.info("User " + user + " attempts to access workflow " +
						Long.toString(wfId) + " that isn't owned by her.");
				throw new AuthorizationFault("User " + user + 
						" doesn't own the workflow with id " + 
						Long.toString(wfId) + ".");
			}

			@SuppressWarnings("unchecked")
			List actors = session
				.createCriteria(Actor.class)
				.add(Restrictions.eq("primaryKey.workflow", wf))
				.add(Restrictions.eq("primaryKey.name", actorNameElement.getText()))
				.list();
			if(actors.size() == 0) {
				throw new ItemNotFoundFault("In workflow with id " +
						Long.toString(wfId)+ ", actor " + 
						actorNameElement.getText() + " doesn't exist.");
			}
			actor = (Actor)actors.get(0);
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null)
				transaction.rollback();
			log.error("Database failed when accessing workflows table.");
			throw new InternalServerFault(
					"Server fault. Please access later.");
		}

		MessageContext inMessageContext = MessageContext.getCurrentMessageContext();
		OperationContext operationContext = inMessageContext.getOperationContext();
		MessageContext outMessageContext = null;
		try {
			 outMessageContext = operationContext.getMessageContext(
					WSDLConstants.MESSAGE_LABEL_OUT_VALUE);
		} catch (AxisFault e) {
			throw new InternalServerFault("Server fault. Please access later.");
		}

		//Construct the return message.
		OMElement response = fac.createOMElement(
				"getActorResultResponse" , awfNS);
		OMElement availElement = fac.createOMElement(
				"isResultAvailable" , awfNS);
		availElement.addChild(fac.createOMText(availElement, 
				manager.attachResult(actor, outMessageContext) 
				? "true" : "false"));
		response.addChild(availElement);
		return response;
	}

	/**
	 * Auto generated method signature. 
	 * Return status of an abstract workflow.
	 * 
	 * @param element
	 * @throws InternalServerFault:
	 * @throws ItemNotFoundFault:
	 * @throws AuthorizationFault:
	 * @throws InvalidArgumentFault:
	 */

	public OMElement getWorkflowStatus(OMElement element)
			throws InternalServerFault, ItemNotFoundFault, AuthorizationFault,
			InvalidArgumentFault {
		element.build();
		element.detach();
		validateMessage(element , "getWorkflowStatus");

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		OMElement workflowIdElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "workflowId"));

		if(tokenElement == null || tokenElement.getText() == null 
			||workflowIdElement == null || workflowIdElement.getText() == null) {
			log.info("Invalid attempt to call getWorkflowStatus " +
					"with empty token or workflow id.");
			throw new InvalidArgumentFault(
					"Token and workflow id cannot be empty.");
		}

		String user = validateToken(tokenElement.getText() , 
				"getWorkflowStatus");
		long wfId = parseId(workflowIdElement.getText());
		Workflow wf = null;

		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();
			@SuppressWarnings("unchecked")
			List workflows = session
				.createCriteria(Workflow.class)
				.add(Restrictions.eq("id" , new Long(wfId)))
				.list();
			if(workflows.size() == 0) {
				throw new ItemNotFoundFault("A workflow with id " + 
						Long.toString(wfId) + " doesn't exist.");
			}

			wf = (Workflow)workflows.get(0);
			if(!wf.getOwner().equals(user)) {
				log.info("User " + user + " attempts to access workflow " +
						Long.toString(wfId) + " that doesn't belong to her.");
				throw new AuthorizationFault("User " + user + 
						" doesn't own the workflow with id " + 
						Long.toString(wfId) + ".");
			}
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null)
				transaction.rollback();
			log.error("Database failed when accessing workflows table.");
			throw new InternalServerFault(
					"Server fault. Please access later.");
		}

		//Construct the return message.
		OMElement response = fac.createOMElement(
				"getWorkflowStatusResponse" , awfNS);
		OMElement statusElement = fac.createOMElement(
				"workflowStatus" , awfNS);
		statusElement.addChild(fac.createOMText(
				statusElement, wf.getStatus().toString()));
		response.addChild(statusElement);

		return response;
	}

	/**
	 * Auto generated method signature. 
	 * Delete an abstract workflow. This operation in unrecoverable.
	 * 
	 * @param element
	 */
	public void deleteWorkflow(OMElement element) {
		element.build();
		element.detach();
		try { validateMessage(element , "deleteWorkflow"); }
		catch (Exception e) { return; }

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		OMElement workflowIdElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "workflowId"));

		if(tokenElement == null || tokenElement.getText() == null) {
			log.info("Invalid attempt to call deleteWorkflow " +
					"with empty token.");
			return;
		}

		String user = null;
		long wfId;
		try { 
			user = validateToken(tokenElement.getText() , 
					"deleteWorkflow");
			wfId = parseId(workflowIdElement.getText());
		} catch (Exception e) {
			return;
		}

		Workflow wf = null;
		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();

			@SuppressWarnings("unchecked")
			List workflows = session
				.createCriteria(Workflow.class)
				.add(Restrictions.eq("id" , new Long(wfId)))
				.list();
			if(workflows.size() == 0) {
				log.info("User " + user + " attempts to delete workflow with id " +
						Long.toString(wfId) + ", which doesn't exist.");
				return;
			}

			// Check if the user owns this workflow.
			wf = (Workflow)workflows.get(0);
			if(!wf.getOwner().equals(user)) {
				log.info("User " + user + " attempts to delete workflow " +
						Long.toString(wfId) + " that isn't owned by her.");
				return;
			}
			manager.deleteWorkflow(wf , session);
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null) 
				transaction.rollback();
			log.info("Database failed when accessing workflows table.");
			return;
		}
	}

	/**
	 * Auto generated method signature. 
	 * Return status of an actor in an abstract workflow.
	 * 
	 * @param element
	 * @throws InternalServerFault:
	 * @throws ItemNotFoundFault:
	 * @throws AuthorizationFault:
	 * @throws InvalidArgumentFault:
	 */

	public OMElement getActorStatus(OMElement element)
			throws InternalServerFault, ItemNotFoundFault, AuthorizationFault,
			InvalidArgumentFault {
		element.build();
		element.detach();
		validateMessage(element , "getActorStatus");

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		OMElement workflowIdElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "workflowId"));
		OMElement actorNameElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "actorName"));

		if(tokenElement == null || 
				tokenElement.getText() == null ||
				workflowIdElement == null || 
				workflowIdElement.getText() == null ||
				actorNameElement == null ||
				actorNameElement.getText() == null) {
			log.info("Invalid attempt to call getActorStatus " +
					"with empty token, workflow id or actor name.");
			throw new InvalidArgumentFault(
					"Token, workflow id and actor name cannot be empty.");
		}

		String user = validateToken(tokenElement.getText() , 
				"getActorStatus");
		long wfId = parseId(workflowIdElement.getText());
		Workflow wf = null;
		Actor actor = null;

		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();

			@SuppressWarnings("unchecked")
			List workflows = session
				.createCriteria(Workflow.class)
				.add(Restrictions.eq("id" , new Long(wfId)))
				.list();
			if(workflows.size() == 0) {
				throw new ItemNotFoundFault("Workflow with id " + 
						Long.toString(wfId) + " does not exist.");
			}

			// Check if the user owns this workflow.
			wf = (Workflow)workflows.get(0);
			if(!wf.getOwner().equals(user)) {
				log.info("User " + user + " attempts to access workflow " +
						Long.toString(wfId) + " that isn't owned by her.");
				throw new AuthorizationFault("User " + user + 
						" doesn't own the workflow with id " + 
						Long.toString(wfId) + ".");
			}

			@SuppressWarnings("unchecked")
			List actors = session
				.createCriteria(Actor.class)
				.add(Restrictions.eq("primaryKey.workflow", wf))
				.add(Restrictions.eq("primaryKey.name", actorNameElement.getText()))
				.list();
			if(actors.size() == 0) {
				throw new ItemNotFoundFault("In workflow with id " +
						Long.toString(wfId)+ ", actor " + 
						actorNameElement.getText() + " doesn't exist.");
			}
			actor = (Actor)actors.get(0);
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null)
				transaction.rollback();
			log.error("Database failed when accessing workflows table.");
			throw new InternalServerFault(
					"Server fault. Please access later.");
		}

		//Construct the return message.
		OMElement response = fac.createOMElement(
				"getActorStatusResponse" , awfNS);
		OMElement statusElement = fac.createOMElement(
				"actorStatus" , awfNS);
		statusElement.addChild(fac.createOMText(
				statusElement, actor.getStatus().toString()));
		response.addChild(statusElement);

		return response;
	}

	/**
	 * Auto generated method signature. 
	 * User login.
	 * 
	 * @param login
	 * @throws InternalServerFault:
	 * @throws AuthorizationFault:
	 * @throws InvalidArgumentFault:
	 */

	public OMElement login(OMElement element) throws InternalServerFault,
			AuthorizationFault, InvalidArgumentFault {
		element.build();
		element.detach();
		validateMessage(element , "login");

		OMElement usernameElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "username"));
		OMElement passwordElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "password"));
		if(usernameElement == null || usernameElement.getText() == null
			|| passwordElement == null || passwordElement.getText() == null) {
			log.info("Invalid attempt to call login with " +
				"empty username or password");
			throw new InvalidArgumentFault(
				"Username or password cannot be empty.");
		}

		String username = usernameElement.getText();
		String password = passwordElement.getText();
		boolean userExisting = true , userVerified = true;
		//TODO: Authenticate the user by contacting the TOLKIN user database.

		if(!userExisting)
			log.info("Attempt to login with nonexisting username " + 
					username + ".");
		if(!userVerified)
			log.info("Attempt to login with wrong password from user " +
					username + ".");
		if(!userExisting || !userVerified)
			throw new AuthorizationFault(
					"Authentication failed. Either user " + username + 
					"doesn't exist, or the password is incorrect.");

		//Create a new web service session and store it into the database.
		WebServiceSession wsSession = new WebServiceSession();
		wsSession.setOwner(username);
		wsSession.setStartingTime(new Date());
		wsSession.setToken(UUID.randomUUID());

		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();
			session.save(wsSession);
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null) 
				transaction.rollback();
			log.error("Database failed when accessing sessions table.");
			throw new InternalServerFault(
					"Server fault. Please access later.");
		}
		log.info("User " + username + " successfully logs in and token " +
				wsSession.getToken() + " is allocated.");

		//Construct the return message.
		OMElement response = fac.createOMElement("loginResponse" , awfNS);
		OMElement tokenElement = fac.createOMElement("token" , awfNS);
		tokenElement.addChild(fac.createOMText(
				tokenElement, wsSession.getToken().toString()));
		response.addChild(tokenElement);
		return response;
	}

	/**
	 * Auto generated method signature. 
	 * Stop the execution of an abstract workflow.
	 * 
	 * @param stopWorkflow
	 */

	public void stopWorkflow(OMElement element) {
		element.build();
		element.detach();
		try { validateMessage(element , "stopWorkflow"); }
		catch (Exception e) { return; }

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		OMElement workflowIdElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "workflowId"));

		if(tokenElement == null || tokenElement.getText() == null) {
			log.info("Invalid attempt to call stopWorkflow " +
					"with empty token.");
			return;
		}

		String user = null;
		long wfId;
		try { 
			user = validateToken(tokenElement.getText() , 
					"stopWorkflow");
			wfId = parseId(workflowIdElement.getText());
		} catch (Exception e) {
			return;
		}

		Workflow wf = null;
		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();

			@SuppressWarnings("unchecked")
			List workflows = session
				.createCriteria(Workflow.class)
				.add(Restrictions.eq("id" , new Long(wfId)))
				.list();
			if(workflows.size() == 0) {
				log.info("User " + user + " attempts to delete workflow with id " +
						Long.toString(wfId) + ", which doesn't exist.");
				return;
			}

			// Check if the user owns this workflow.
			wf = (Workflow)workflows.get(0);
			if(!wf.getOwner().equals(user)) {
				log.info("User " + user + " attempts to stop workflow " +
						Long.toString(wfId) + " that isn't owned by her.");
				return;
			}
			manager.stopWorkflow(wf , session);
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null) 
				transaction.rollback();
			log.error("Database failed when accessing workflows table.");
			return;
		}
	}

	/**
	 * Auto generated method signature. 
	 * Require the list of all supported programs.
	 * 
	 * @param element
	 * @throws InternalServerFault:
	 * @throws AuthorizationFault:
	 * @throws InvalidArgumentFault:
	 */

	public OMElement getSupportedPrograms(OMElement element)
			throws InternalServerFault, AuthorizationFault,
			InvalidArgumentFault {
		element.build();
		element.detach();
		validateMessage(element , "getSupportedPrograms");

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));

		if(tokenElement == null || tokenElement.getText() == null) {
			log.info("Invalid attempt to call getSupportedPrograms " +
					"with empty token.");
			throw new InvalidArgumentFault("Token cannot be empty.");
		}
		validateToken(tokenElement.getText() , "getSupportedPrograms");

		//Construct the return message.
		OMElement response = fac.createOMElement(
				"getSupportedProgramsResponse" , awfNS);
		OMElement docElement = fac.createOMElement(
				"supportedProgramsDocument" , awfNS);
		docElement.addChild(fac.createOMText(docElement , 
				sdString));
		response.addChild(docElement);
		return response;
	}

	/**
	 * Auto generated method signature. 
	 * Submit an abstract workflow.
	 * 
	 * @param element
	 * @throws InternalServerFault:
	 * @throws DataSizeLimitFault:
	 * @throws AuthorizationFault:
	 * @throws ParseFault:
	 * @throws WorkflowValidationFault:
	 * @throws InvalidArgumentFault:
	 */

	public OMElement submitWorkflow(OMElement element)
			throws InternalServerFault, DataSizeLimitFault, AuthorizationFault,
			ParseFault, WorkflowValidationFault, InvalidArgumentFault {
		element.build();
		element.detach();
		validateMessage(element , "submitWorkflow");

		OMElement tokenElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "token"));
		OMElement awfElement = element.getFirstChildWithName(
				new QName(AWFNamespaceURI , "workflow"));

		if(tokenElement == null || 
				tokenElement.getText() == null ||
				awfElement == null ||
				awfElement.getText() == null) {
			log.info("Invalid attempt to call submitWorkflow " +
					"with empty token or workflow.");
			throw new InvalidArgumentFault(
					"Token and workflow cannot be empty.");
		}

		String awf = awfElement.getText();
		String user = validateToken(tokenElement.getText() , "submitWorkflow");
		Document awfDoc = null;
		try {
			awfDoc = documentBuilder.parse(
					new InputSource(new StringReader(awf)));
		} catch (Exception e) {
			throw new WorkflowValidationFault("Abstract workflow isn't well-formed: " +
					e.getMessage());
		} 
		manager.validateWorkflow(awfDoc);

		MessageContext incomingContext = MessageContext.getCurrentMessageContext();
		manager.verifyWorkflow(awfDoc, user , incomingContext);
		Workflow wf = manager.buildKeplerWorkflow(awfDoc , incomingContext);

		/*
		 * Run the newly-born workflow. 
		 * Note: 1\. The workflow is run in a different thread, thus the web server 
		 *          doesn't wait for the result.
		 *       2\. Only id of the workflow is passed and the workflow object is reloaded
		 *          from database in the thread the runs the workflow. It is NOT SAFE
		 *          to pass Hibernate managed objects among different threads because 
		 *          of issues about session management and lazy initialization.
		 */
		manager.runKeplerWorkflow(wf.getId());

		//Construct the return message.
		OMElement response = fac.createOMElement("submitWorkflowResponse" , awfNS);
		OMElement idElement = fac.createOMElement("workflowId" , awfNS);
		idElement.addChild(fac.createOMText(idElement , Long.toString(wf.getId())));
		response.addChild(idElement);
		return response;
	}

	/*
	 * Validate the incoming SOAP messages against WSDL definitions.
	 */
	private void validateMessage(OMElement element , String method) 
		throws InternalServerFault , InvalidArgumentFault {
		if(messageValidator == null) {
			log.error("XML schema validator for incoming SOAP messages " +
					"is not properly initialized.");
			throw new InternalServerFault(
					"Server fault, please access later.");
		}

		try {
			messageValidator.validate(new DOMSource(XMLUtils.toDOM(element)));
		} catch (Exception e) {
			log.info("Bad request message when calling method " + method);
			throw new InvalidArgumentFault("Bad request message.");
		}
	}

	/*
	 * Validate that the token represent an active session. If this is the
	 * case, the owner of the token is returned. Otherwise, an exception 
	 * is thrown.
	 */
	private String validateToken(String token , String method) 
		throws InvalidArgumentFault , InternalServerFault {
		WebServiceSession wss = null;
		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().getCurrentSession();
			transaction = session.beginTransaction();
			@SuppressWarnings("unchecked")
			List wsSessions = session
				.createCriteria(WebServiceSession.class)
				.add(Restrictions.eq("token", UUID.fromString(token)))
				.list();

			if(wsSessions.size() == 0) {
				log.info("Can't find token " + token + " when calling " + 
						method + ".");
				throw new InvalidArgumentFault("Token " + token + 
						" doesn't exist.");
			}

			wss = (WebServiceSession)wsSessions.get(0);
			if(new Date().after(new Date(wss.getStartingTime().getTime() + 
					TOKEN_LIFE_TIME))) {
				//This session had already expired. Evict it from database.
				session.delete(wss);
				transaction.commit();
				log.info("Attempt to use expired token " + token +
						" when calling " + method + ".");
				throw new InvalidArgumentFault("The token " + token + 
						" you are using had already expired. Please log in again.");
			}
			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null)
				transaction.rollback();
			log.error("Database failed when trying to validate token " +
					token + " while calling " + method + ".");
			throw new InternalServerFault("Server fault. Please access later.");
		}

		return wss.getOwner();
	}

	/*
	 * Parse a long id from a String.
	 */
	private long parseId(String id) throws InvalidArgumentFault {
		try { 
			return Long.parseLong(id); 
		} catch (NumberFormatException e) {
			throw new InvalidArgumentFault("Id " + id + 
					" is unrecognizable.");
		}
	}
}

</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](AbstractWorkflowServiceSkeleton%3Faction=edit.html) - [History](AbstractWorkflowServiceSkeleton%3Faction=diff.html) - [Print](AbstractWorkflowServiceSkeleton%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:25 PM</div>

</div>