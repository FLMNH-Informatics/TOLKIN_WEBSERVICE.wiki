<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.WorkflowBuilder"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](WorkflowBuilder.html)
*   [Edit](WorkflowBuilder%3Faction=edit.html)
*   [History](WorkflowBuilder%3Faction=diff.html)
*   [Print](WorkflowBuilder%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# WorkflowBuilder

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh;

import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.RandomAccessFile;
import java.io.StringWriter;
import java.util.Date;
import java.util.HashMap;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;

import org.hibernate.Session;
import org.hibernate.Transaction;
import org.jdom.DocType;
import org.jdom.Document;
import org.jdom.Element;
import org.jdom.input.DOMBuilder;
import org.jdom.output.Format;
import org.jdom.output.XMLOutputter;

import edu.ufl.flmnh.db.Actor;
import edu.ufl.flmnh.db.HibernateUtil;
import edu.ufl.flmnh.db.Workflow;
import edu.ufl.flmnh.db.Actor.ActorStatus;

/*
 * Build a Kepler workflow from an abstract workflow. This is a 
 * package-private class and should only be accessed from an
 * instance of WorkflowManager.
 */
class WorkflowBuilder {
	/* Shell command builders for installed programs. */
	private static Map<String , ShellBuilder> shellBuilders;

	private static DocType momlDocType = new DocType(
			"entity" , 
			"-//UC Berkeley//DTD MoML 1//EN" , 
			"http://ptolemy.eecs.berkeley.edu/xml/dtd/MoML_1.dtd");

	private static DOMBuilder domBuider = new DOMBuilder();

	static {
		_initializeShellBuilders();
	}

	/* The abstract workflow to be translated. */
	private Document abstractWf;

	/* The Kepler workflow corresponding to the abstract workflow. */
	private Document keplerWf;

	/* Ordinal number for External Execution actor. */
	private int externalExecutionOrdinal;

	/* Ordinal number for Boolean Switch actor. */
	private int booleanSwitchOrdinal;

	/* Ordinal number for Expression actor. */
	private int expressionOrdinal;

	/* Ordinal number for relation. */
	private int relationOrdinal;

	/* 
	 * Local directory where input files of the workflow is saved. Usually a 
	 * first-level sub-directory of rootInputDir.
	 */
	private String inputDir;

	/* 
	 * HPC working directory of the current Kepler workflow. Usually a first 
	 * -level sub-directory of rootWorkflowDir.
	 */
	private String workingDir;

	/* XML file name of the Kepler workflow. */
	private String keplerWfFile;

	/* All actors in this abstract workflow. */
	private Map<String , AbstractActor> actors = new HashMap<String , AbstractActor>();

	public WorkflowBuilder() { }

	public Workflow build(String inputDir , String workingDir , 
			String kwfFile , org.w3c.dom.Document awf) 
		throws IOException , ShellBuildException {
		/* 
		 * org.w3c.dom.Document is used for the sake of API independence. Internally, 
		 * a JDOM Document is used because it is my favorite XML API.
		 */
		_prepare(inputDir , workingDir , kwfFile , domBuider.build(awf));
		String wfName = abstractWf.getRootElement().getAttributeValue("name");
		String owner = abstractWf.getRootElement().getAttributeValue("owner");
		Element rootElement = new Element("entity");
		rootElement.setAttribute("name", wfName);
		rootElement.setAttribute("class" , "ptolemy.actor.TypedCompositeActor");

		keplerWf = new Document(rootElement , momlDocType);

		_findActors();
		Workflow.Director director = _addDirector();
		StringWriter writer = new StringWriter();
		new XMLOutputter(Format.getCompactFormat()).output(abstractWf, writer);

		Workflow wf = new Workflow();
		wf.setName(wfName);
		wf.setContent(writer.toString());
		wf.setDirector(director);
		wf.setInputDir(inputDir);
		wf.setKeplerFileName(keplerWfFile);
		wf.setRootWorkingDir(workingDir);
		wf.setStatus(Workflow.WorkflowStatus.NOT_STARTED);
		wf.setOwner(owner);
		wf.setCreatingTime(new Date());

		Transaction transaction = null;
		Session session = null;
		try {
			session = HibernateUtil.getSessionFactory().
				getCurrentSession();
			transaction = session.beginTransaction();
			session.save(wf);
			long wfId = wf.getId();

			/* 
			 * Prepare Kepler actors, relations, and links for each  
			 * abstract actor and add them into the Kepler workflow. 
			 */
			for(Iterator<AbstractActor> iter = actors.values().
				iterator() ; iter.hasNext() ; )
				iter.next().prepareKeplerElements(wfId);

			/* Connect all actors. This finishes the building process. */
			_connectActors();

			/* Save all actors into the workflow status information database. */
			for(Iterator<AbstractActor> iter = actors.values().
				iterator() ; iter.hasNext() ; ) {
				AbstractActor aa = iter.next();
				Actor actor = new Actor();
				actor.setWorkflow(wf);
				actor.setName(aa.name);
				actor.setNumOfCpusNeeded(aa.nCPU);
				actor.setStatus(ActorStatus.NOT_STARTED);
				actor.setIntermediateResult(workingDir + File.separator + 
						aa.program + ".tar.gz");
				actor.setCommand(aa.shellCommand);
				session.save(actor);
			}

			/* 
			 * Write the generated Kepler workflow into the disk file. The file 
			 * will be created if it doesn't exist. If it already exists it will
			 * be truncated to 0 byte first. 
			 */
			new RandomAccessFile(keplerWfFile , "rw").setLength(0);
			FileOutputStream fos = new FileOutputStream(keplerWfFile);
			new XMLOutputter(Format.getPrettyFormat()).output(keplerWf , fos);
			fos.close();

			transaction.commit();
		} catch (RuntimeException e) {
			if(transaction != null) 
				transaction.rollback();
			throw e;
		}

		return wf;
	}

	private void _prepare(String inputDir , String workingDir , 
			String kwfFile , Document awf) {
		this.inputDir = inputDir;
		this.workingDir = workingDir;
		this.keplerWfFile = kwfFile;
		this.abstractWf = awf;
		externalExecutionOrdinal = 1;
		booleanSwitchOrdinal = 1;
		expressionOrdinal = 1;
		relationOrdinal = 1;
	}

	/*
	 * Select and add a director according to the abstract workflow's topology. Currently
	 * our principle for director selection is:
	 * 1\. If there is only one actor in the workflow, SDF (synchronous data flow) is chosen.
	 * 2\. If there is only a linear processing chain, DDF (dynamic data flow) is chosen.
	 * 3\. If there are bifurcates or multi-furcates in the processing chain, PN (process 
	 *    networks) is chosen.
	 */
	private Workflow.Director _addDirector() {
		if( actors.size() == 1 )
			return _addSDFDirector();

		// Actor with more than one input/output makes the abstract workflow nonlinear.
		Iterator<AbstractActor> iter = actors.values().iterator();
		while(iter.hasNext()) {
			AbstractActor aa = iter.next();
			if( aa.inputLinks.size() > 1 || aa.outputLinks.size() > 1)
				return _addPNDirector();
		}

		// Otherwise, DDF is the suitable choice.
		return _addDDFDirector();
	}

	/*
	 * Add a synchronous data flow (SDF) director. SDF is used only when the abstract workflow
	 * contains a single actor. 
	 */
	private Workflow.Director _addSDFDirector() {
		Element propertyElement = new Element("property");
		propertyElement.setAttribute("name" , "SDF Director");
		propertyElement.setAttribute("class" , 
				"ptolemy.domains.sdf.kernel.SDFDirector");

		Element propertyIterationsElement = new Element("property");
		propertyIterationsElement.setAttribute("name" , "iterations");
		propertyIterationsElement.setAttribute("class" , 
				"ptolemy.data.expr.Parameter");
		propertyElement.addContent(propertyIterationsElement);

		Element propertyAllowDisconnectedGraphsElement = new Element("property");
		propertyAllowDisconnectedGraphsElement.setAttribute("name" , 
				"allowDisconnectedGraphs");
		propertyAllowDisconnectedGraphsElement.setAttribute("class" , 
				"ptolemy.data.expr.Parameter");
		propertyAllowDisconnectedGraphsElement.setAttribute("value" , 
				"false");
		propertyElement.addContent(propertyAllowDisconnectedGraphsElement);

		keplerWf.getRootElement().addContent(propertyElement);
		return Workflow.Director.SDF;
	}

	/*
	 * Add a dynamic data flow (DDF) director. DDF is used when the abstract workflow is composed
	 * of a linear processing chain. In this situation, boolean switches are used to determine
	 * if the previous actor finishes successfully.
	 */
	private Workflow.Director _addDDFDirector() {
		Element propertyElement = new Element("property");
		propertyElement.setAttribute("name" , "DDF Director");
		propertyElement.setAttribute("class", "ptolemy.domains.ddf.kernel.DDFDirector");

		Element propertyIterationsElement = new Element("property");
		propertyIterationsElement.setAttribute("name" , "iterations");
		propertyIterationsElement.setAttribute("class" , "ptolemy.data.expr.Parameter");
		propertyIterationsElement.setAttribute("value" , "1");
		propertyElement.addContent(propertyIterationsElement);

		keplerWf.getRootElement().addContent(propertyElement);
		return Workflow.Director.DDF;
	}

	/*
	 * Add a process networks (PN) director. PN is used when there are bifurcates or multi-furcates
	 * in the processing chain. Multiple actors needs to run in parallel in this situation.
	 */
	private Workflow.Director _addPNDirector() {
		Element propertyElement = new Element("property");
		propertyElement.setAttribute("name" , "PN Director");
		propertyElement.setAttribute("class", 
				"ptolemy.domains.pn.kernel.PNDirector");

		Element propertyInitialQueueCapacityElement = new Element("property");
		propertyInitialQueueCapacityElement.setAttribute("name" , 
				"initialQueueCapacity");
		propertyInitialQueueCapacityElement.setAttribute("class" , 
				"ptolemy.data.expr.Parameter");
		propertyInitialQueueCapacityElement.setAttribute("value" , 
				"1");
		propertyElement.addContent(propertyInitialQueueCapacityElement);

		Element propertyMaximumQueueCapacityElement = new Element("property");
		propertyMaximumQueueCapacityElement.setAttribute("name" , 
				"maximumQueueCapacity");
		propertyMaximumQueueCapacityElement.setAttribute("class" , 
				"ptolemy.data.expr.Parameter");
		propertyMaximumQueueCapacityElement.setAttribute("value" , 
				"65536");
		propertyElement.addContent(propertyMaximumQueueCapacityElement);

		keplerWf.getRootElement().addContent(propertyElement);
		return Workflow.Director.PN;
	}

	/*
	 * Create a relation according to current relation cardinal number 
	 * and the given width parameter. A relation looks like the following:
	 * 
	 * <relation name="relation1" class="ptolemy.actor.TypedIORelation">
	 *     <property name="width" class="ptolemy.data.expr.Parameter" value="1"></property>
	 * </relation>
	 */
	private Element createRelation(int width) {
		Element relationElement = new Element("relation");
		relationElement.setAttribute("name" , 
				"relation" + Integer.toString(relationOrdinal++));
		relationElement.setAttribute("class" , "ptolemy.actor.TypedIORelation");

		Element propertyElement = new Element("property");
		propertyElement.setAttribute("name" , "width");
		propertyElement.setAttribute("class" , "ptolemy.data.expr.Parameter");
		propertyElement.setAttribute("value" , Integer.toString(width));
		relationElement.addContent(propertyElement);

		return relationElement;
	}

	/*
	 * Create a default Expression actor according to the given expr parameter.
	 * This actor has one integer input port and one boolean output port. This actor
	 * looks like the following:
	 * 
	 * <entity name="Expression1" class="ptolemy.actor.lib.Expression">
	 *     <property name="expression" class="ptolemy.kernel.util.StringAttribute" 
	 *     		value="exitCode==0"/>
	 *     <port name="output" class="ptolemy.actor.TypedIOPort">
	 *         <property name="output"/>
	 *         <property name="_type" class="ptolemy.actor.TypeAttribute" value="boolean">
	 *         </property>
	 *     </port>
	 *     <port name="exitCode" class="ptolemy.actor.TypedIOPort">
	 *         <property name="input"/>
	 *         <property name="_type" class="ptolemy.actor.TypeAttribute" value="int">
	 *         </property>
	 *     </port>
	 * </entity>
	 */
	private Element createDefaultExpressionActor() {
		Element expressionElement = new Element("entity");
		expressionElement.setAttribute("name" , 
				"Expression" + Integer.toString(expressionOrdinal++));
		expressionElement.setAttribute("class" , "ptolemy.actor.lib.Expression");

		Element propertyExpressionElement = new Element("property");
		propertyExpressionElement.setAttribute("name" , "expression");
		propertyExpressionElement.setAttribute("class" , 
				"ptolemy.kernel.util.StringAttribute");
		propertyExpressionElement.setAttribute("value" , 
				"exitCode==0");
		expressionElement.addContent(propertyExpressionElement);

		Element portOutputElement = new Element("port");
		portOutputElement.setAttribute("name" , "output");
		portOutputElement.setAttribute("class" , 
				"ptolemy.actor.TypedIOPort");
		Element propertyElement1 = new Element("property");
		propertyElement1.setAttribute("name" , "output");
		portOutputElement.addContent(propertyElement1);
		Element propertyElement2 = new Element("property");
		propertyElement2.setAttribute("name" , "_type");
		propertyElement2.setAttribute("class" , 
				"ptolemy.actor.TypeAttribute");
		propertyElement2.setAttribute("value" , "boolean");
		portOutputElement.addContent(propertyElement2);
		expressionElement.addContent(portOutputElement);

		Element portInputElement = new Element("port");
		portInputElement.setAttribute("name" , "exitCode");
		portInputElement.setAttribute("class" , 
				"ptolemy.actor.TypedIOPort");
		Element propertyElement3 = new Element("property");
		propertyElement3.setAttribute("name" , "input");
		portInputElement.addContent(propertyElement3);
		Element propertyElement4 = new Element("property");
		propertyElement4.setAttribute("name" , "_type");
		propertyElement4.setAttribute("class" , 
				"ptolemy.actor.TypeAttribute");
		propertyElement4.setAttribute("value" , "int");
		portInputElement.addContent(propertyElement4);
		expressionElement.addContent(portInputElement);

		return expressionElement;
	}

	/*
	 * Create a Boolean Switch actor. This actor looks like the following:
	 * 
	 * <entity name="Boolean Switch1" class="ptolemy.actor.lib.BooleanSwitch">
	 *     <port name="control" class="ptolemy.actor.TypedIOPort">
	 *         <property name="input"/>
	 *     </port>
	 * </entity>
	 */
	private Element createBooleanSwitchActor() {
		Element booleanSwitchElement = new Element("entity");
		booleanSwitchElement.setAttribute("name" , 
				"Boolean Switch" + Integer.toString(booleanSwitchOrdinal++));
		booleanSwitchElement.setAttribute("class" , "ptolemy.actor.lib.BooleanSwitch");

		Element portElement = new Element("port");
		portElement.setAttribute("name" , "control");
		portElement.setAttribute("class" , "ptolemy.actor.TypedIOPort");
		Element propertyElement = new Element("property");
		propertyElement.setAttribute("name" , "input");
		portElement.addContent(propertyElement);
		booleanSwitchElement.addContent(portElement);

		return booleanSwitchElement;
	}

	/*
	 * Create an External Execution actor according to the given cmd parameter and 
	 * input/output ports. This actor, without additional input/output ports, looks 
	 * like the following.
	 * 
	 * <entity name="External Execution1" class="ptolemy.actor.lib.Exec">
	 *     <property name="firingCountLimit" class="ptolemy.data.expr.Parameter" value="1"/>
	 *     <property name="command" class="ptolemy.actor.parameters.PortParameter" 
	 *     		value="echo &quot;Hello World&quot;"/>
	 *     <property name="directory" class="ptolemy.data.expr.FileParameter" value="$CWD"/>
	 *     <property name="environment" class="ptolemy.data.expr.Parameter" 
	 *     		value="{{name = &quot;&quot;, value = &quot;&quot;}}"/>
	 *     <property name="prependPlatformDependentShellCommand" class="ptolemy.data.expr.Parameter" 
	 *     		value="false"/>
	 *     <property name="throwExceptionOnNonZeroReturn" class="ptolemy.data.expr.Parameter" 
	 *     		value="true"/>
	 *     <property name="waitForProcess" class="ptolemy.data.expr.Parameter" value="true"/>
	 *     <port name="output" class="ptolemy.actor.TypedIOPort">
	 *         <property name="output"/>
	 *     </port>
	 *     <port name="command" class="ptolemy.actor.parameters.ParameterPort">
	 *         <property name="input"/>
	 *     </port>
	 *     <port name="error" class="ptolemy.actor.TypedIOPort">
	 *         <property name="output"/>
	 *     </port>
	 *     <port name="input" class="ptolemy.actor.TypedIOPort">
	 *         <property name="input"/>
	 *     </port>
	 *     <port name="exitCode" class="ptolemy.actor.TypedIOPort">
	 *         <property name="output"/>
	 *     </port>
	 * </entity>
	 */
	private Element createExternalExecutionActor(String cmd) {
		Element externalExecutionElement = new Element("entity");
		externalExecutionElement.setAttribute("name" , 
				"External Execution" + Integer.toString(externalExecutionOrdinal++));
		externalExecutionElement.setAttribute("class" , "ptolemy.actor.lib.Exec");

		Element propertyElement1 = new Element("property");
		propertyElement1.setAttribute("name" , "firingCountLimit");
		propertyElement1.setAttribute("class" , "ptolemy.data.expr.Parameter");
		propertyElement1.setAttribute("value" , "1");
		externalExecutionElement.addContent(propertyElement1);

		Element propertyElement2 = new Element("property");
		propertyElement2.setAttribute("name" , 
				"command");
		propertyElement2.setAttribute("class" , 
				"ptolemy.actor.parameters.PortParameter");
		propertyElement2.setAttribute("value" , cmd);
		externalExecutionElement.addContent(propertyElement2);

		Element propertyElement3 = new Element("property");
		propertyElement3.setAttribute("name" , "directory");
		propertyElement3.setAttribute("class" , 
				"ptolemy.data.expr.FileParameter");
		propertyElement3.setAttribute("value" , "$CWD");
		externalExecutionElement.addContent(propertyElement3);

		Element propertyElement4 = new Element("property");
		propertyElement4.setAttribute("name" , "environment");
		propertyElement4.setAttribute("class" , "ptolemy.data.expr.Parameter");
		propertyElement4.setAttribute("value" , "{{name = \"\", value = \"\"}}");
		externalExecutionElement.addContent(propertyElement4);

		Element propertyElement5 = new Element("property");
		propertyElement5.setAttribute("name" , 
				"prependPlatformDependentShellCommand");
		propertyElement5.setAttribute("class" , 
				"ptolemy.data.expr.Parameter");
		propertyElement5.setAttribute("value" , 
				"false");
		externalExecutionElement.addContent(propertyElement5);

		Element propertyElement6 = new Element("property");
		propertyElement6.setAttribute("name" , 
				"throwExceptionOnNonZeroReturn");
		propertyElement6.setAttribute("class" , 
				"ptolemy.data.expr.Parameter");
		propertyElement6.setAttribute("value" , 
				"true");
		externalExecutionElement.addContent(propertyElement6);

		Element propertyElement7 = new Element("property");
		propertyElement7.setAttribute("name" , "waitForProcess");
		propertyElement7.setAttribute("class" , "ptolemy.data.expr.Parameter");
		propertyElement7.setAttribute("value" , "true");
		externalExecutionElement.addContent(propertyElement7);

		Element portOutputElement = new Element("port");
		portOutputElement.setAttribute("name" , "output");
		portOutputElement.setAttribute("class" , "ptolemy.actor.TypedIOPort");
		Element propertyElement8 = new Element("property");
		propertyElement8.setAttribute("name" , "output");
		portOutputElement.addContent(propertyElement8);
		externalExecutionElement.addContent(portOutputElement);

		Element portCommandElement = new Element("port");
		portCommandElement.setAttribute("name" , "command");
		portCommandElement.setAttribute("class" , 
				"ptolemy.actor.parameters.ParameterPort");
		Element propertyElement9 = new Element("property");
		propertyElement9.setAttribute("name" , "input");
		portCommandElement.addContent(propertyElement9);
		externalExecutionElement.addContent(portCommandElement);

		Element portErrorElement = new Element("port");
		portErrorElement.setAttribute("name" , "error");
		portErrorElement.setAttribute("class" , "ptolemy.actor.TypedIOPort");
		Element propertyElement10 = new Element("property");
		propertyElement10.setAttribute("name" , "output");
		portErrorElement.addContent(propertyElement10);		
		externalExecutionElement.addContent(portErrorElement);

		Element portInputElement = new Element("port");
		portInputElement.setAttribute("name" , "input");
		portInputElement.setAttribute("class" , "ptolemy.actor.TypedIOPort");
		Element propertyElement11 = new Element("property");
		propertyElement11.setAttribute("name" , "input");
		portInputElement.addContent(propertyElement11);
		externalExecutionElement.addContent(portInputElement);

		Element portExitCodeElement = new Element("port");
		portExitCodeElement.setAttribute("name" , "exitCode");
		portExitCodeElement.setAttribute("class" , "ptolemy.actor.TypedIOPort");
		Element propertyElement12 = new Element("property");
		propertyElement12.setAttribute("name" , "output");
		portExitCodeElement.addContent(propertyElement12);
		externalExecutionElement.addContent(portExitCodeElement);

		return externalExecutionElement;
	}

	/*
	 * Create a Kepler link. This link looks like the following:
	 * <link port="actor.port" relation="relation"/>
	 */
	private Element createLink(String actor , String port , String relation) {
		Element linkElement = new Element("link");
		linkElement.setAttribute("port" , actor + "." + port);
		linkElement.setAttribute("relation" , relation);

		return linkElement;
	}

	/*
	 * Find all actors in the abstract workflow.
	 */
	private void _findActors() {
		Element aw = abstractWf.getRootElement();
		@SuppressWarnings("unchecked")
		List actorsList = aw.getChildren("actor" , WorkflowManager.awdNamespace);
		for(Object o : actorsList ) {
			AbstractActor aa = new AbstractActor((Element)o);
			actors.put(aa.name, aa);
		}

		@SuppressWarnings("unchecked")
		List links = aw.getChildren("link" , WorkflowManager.awdNamespace);
		/* Map from relation name to input/output link. */
		Map<String , Element> inputs = new HashMap<String , Element>();
		Map<String , Element> outputs = new HashMap<String , Element>();
		for(Object o : links ) {
			Element link = (Element)o;
			String type = link.getAttributeValue("type");
			if(type.equals("in"))
				inputs.put(link.getAttributeValue("relation") , link);
			else if(type.equals("out"))
				outputs.put(link.getAttributeValue("relation") , link);
		}

		for(Entry<String , Element> entry : inputs.entrySet()) {
			Element inLink = entry.getValue();
			actors.get(inLink.getAttributeValue("actor")).inputLinks.
				put(inLink.getAttributeValue("port") , 
						outputs.get(entry.getKey()));
		}

		for(Entry<String , Element> entry : outputs.entrySet()) {
			Element outLink = entry.getValue();
			actors.get(outLink.getAttributeValue("actor")).outputLinks.
				put(outLink.getAttributeValue("port"), 
						inputs.get(entry.getKey()));
		}
	}

	/*
	 * Connect all actors with Boolean Switches and Links.
	 */
	private void _connectActors() {
		Element root = keplerWf.getRootElement();

		Iterator<AbstractActor> iter = actors.values().iterator();
		while(iter.hasNext()) {
			AbstractActor aa = iter.next();

			/* Connect each actor with its input actor(s) by Kepler Boolean 
			 * Switch actor(s). This is enough for connecting all actors.
			 */
			Iterator<Element> ii = aa.inputLinks.values().iterator();
			while(ii.hasNext()) {
				String oaName = ii.next().getAttributeValue("actor");
				AbstractActor oaa = actors.get(oaName);

				/* Add a Boolean Switch Kepler actor. */
				Element bsElement = createBooleanSwitchActor();
				String bsName = bsElement.getAttributeValue("name");
				root.addContent(bsElement);

				/* Connect the output port of the External Execution Kepler 
				 * actor of oaa to the input port of the Boolean Switch Kepler
				 * actor. Note half of this connection has already been built.
				 */
				root.addContent(createLink(bsName , "input" , 
						oaa.orElement.getAttributeValue("name")));

				/* Connect the output port of the Expression Kepler actor of 
				 * oaa to the control port of the Boolean Switch Kepler actor.
				 * Note half of this connection has already been built.
				 */
				root.addContent(createLink(bsName , "control" , 
						oaa.erElement.getAttributeValue("name")));

				/* Connect the trueOutput port of the Boolean Switch Kepler 
				 * actor to the trigger port of the External Execution Kepler
				 * actor of aa. 
				 */
				Element rElement = createRelation(1);
				String rName = rElement.getAttributeValue("name");
				root.addContent(rElement);
				root.addContent(createLink(bsName , "trueOutput" , rName));
				root.addContent(createLink(aa.eeElement.getAttributeValue("name") , 
						"trigger" , rName));
			}
		}
	}

	/*
	 * A package-private inner class which represents an actor in the abstract workflow.
	 */
	class AbstractActor {
		/* Name of me. */
		public String name;

		/* The program that I am running. */
		public String program;

		/* How many CPUs are needed to run me. */
		public int nCPU = 0;

		/* The JDOM element that represents the abstract actor. */
		public Element element;

		/* The JDOM element that represents the Kepler External Execution actor. */
		public Element eeElement;

		/* The JDOM element that represents the Kepler Expression actor. */
		public Element exprElement;

		/* The JDOM element that represents the Kepler Relation connected with the 
		 * output port of the External Execution actor. This Relation will in the 
		 * future be connected by the input port of a Boolean Switch Kepler actor.
		 */
		public Element orElement;

		/* The JDOM element that represents the Kepler Relation connected with the
		 * output port of the Expression actor.	This Relation will in the future be 
		 * connected by the control port of a Boolean Switch Kepler actor.
		 */
		public Element erElement;

		/* The JDOM element that represents the Kepler Relation connected with the 
		 * exitCode port of the External Execution actor and the exitCode port of 
		 * the Expression actor.
		 */
		public Element eerElement;

		/* The JDOM element that represents the Kepler Link connecting the output  
		 * port of the External Execution actor with its correspondent Relation.
		 */
		public Element oelElement;

		/* The JDOM element that represents the Kepler Link connecting the exitCode 
		 * port of the External Execution actor with its correspondent Relation.
		 */
		public Element eelElement;

		/*
		 * The JDOM element that represents the Kepler Link connecting the exitCode
		 * port of the Expression actor with its correspondent Relation.
		 */
		public Element exlElement;

		/* The JDOM element that represents the Kepler Link connecting the output 
		 * port of the Expression actor with its correspondent Relation.
		 */
		public Element oxlElement;

		/* Actors which produce input for me. This map maps the connected port name 
		 * to the actor which produces the input. 
		 */
		public Map<String , Element> inputLinks = new HashMap<String , Element>();

		/* Actors which accept output from me. The map maps the connected port name
		 * to the actor which accepts the output. 
		 */
		public Map<String , Element> outputLinks = new HashMap<String , Element>();

		/* 
		 * Types of the inputs and outputs. If an input is not specified, either this 
		 * input is optional and ignored, or it comes from another actor. If an output 
		 * is not specified, it just uses default type (because outputs are always 
		 * generated, but they may have different types).
		 */
		public Map<String , String> inputTypes = new HashMap<String , String>();
		public Map<String , String> outputTypes = new HashMap<String , String>();

		/* Values of parameters. If a parameter is not specified, it must be optional
		 * and can be ignored. 
		 */
		public Map<String , String> parameterValues = new HashMap<String , String>();

		/* The shell command run on the HPC when the actor is fired. */
		public String shellCommand;

		public AbstractActor(Element ele) {
			this.name = ele.getAttributeValue("name");
			this.program = ele.getAttributeValue("program");
			this.element = ele;

			List inputs = ele.getChildren("input" , WorkflowManager.awdNamespace);
			for(Object o : inputs) {
				Element input = (Element)o;
				inputTypes.put(input.getAttributeValue("name"), 
						input.getAttributeValue("type"));
			}

			List outputs = ele.getChildren("output" , WorkflowManager.awdNamespace);
			for(Object o : outputs) {
				Element output = (Element)o;
				outputTypes.put(output.getAttributeValue("name"), 
						output.getAttributeValue("type"));
			}

			List parameters = ele.getChildren("parameter" , WorkflowManager.awdNamespace);
			for(Object o : parameters) {
				Element parameter = (Element)o;
				parameterValues.put(parameter.getAttributeValue("name"), 
						parameter.getAttributeValue("value"));
			}
		}

		/*
		 * Build the shell command to be run when this actor is fired.
		 */
		private void buildShellCommand(String actorWorkingDir) {
			ShellBuilder builder = shellBuilders.get(program);
			shellCommand = null;
			if(builder != null) {
				shellCommand = builder.doBuild(this);
				nCPU = builder.getNumberOfCPUs();
			}
		}

		/*
		 * Build all the JDOM elements for me. An External Execution actor, an
		 * Expression actor, three Relations, and four Links need to be built 
		 * normally. If outputActors is empty, which means no actor is waiting
		 * for our output, nothing needs to be done except building the shell 
		 * command and create the External Execution actor.
		 */
		public void prepareKeplerElements(long wfId) {
			buildShellCommand(workingDir + File.separator + this.name);
			eeElement = createExternalExecutionActor("wfcli -w" + 
					Long.toString(wfId) + " -a" + name);		
			keplerWf.getRootElement().addContent(eeElement);

			if(outputLinks.size() != 0) {
				exprElement = createDefaultExpressionActor();
				erElement = createRelation(1);
				orElement = createRelation(1);
				eerElement = createRelation(1);
				oelElement = createLink(eeElement.getAttributeValue("name") , 
					"output" , orElement.getAttributeValue("name"));
				eelElement = createLink(eeElement.getAttributeValue("name") ,
					"exitCode" , eerElement.getAttributeValue("name"));
				exlElement = createLink(exprElement.getAttributeValue("name") , 
					"exitCode" , eerElement.getAttributeValue("name"));
				oxlElement = createLink(exprElement.getAttributeValue("name") ,
					"output" , erElement.getAttributeValue("name"));
				keplerWf.getRootElement().addContent(exprElement).
					addContent(erElement).addContent(orElement).
					addContent(eerElement).addContent(oelElement).
					addContent(eelElement).addContent(exlElement).
					addContent(oxlElement);
			}
		}

		public AbstractActor getActorByName(String name) {
			return actors.get(name);
		}
	}

	/*
	 * Initialize shell builders for currently known programs. We can 
	 * also use forClass to dynamically initialize a shell builder in 
	 * the future, or use a XML configuration file.
	 */
	private static void _initializeShellBuilders() {
		shellBuilders = new HashMap<String , ShellBuilder>();
		shellBuilders.put("muscle", new MuscleShellBuilder());
		shellBuilders.put("kalign2", new Kalign2ShellBuilder());
		shellBuilders.put("mafft", new MafftShellBuilder());
		shellBuilders.put("clustalw2", new ClustalW2ShellBuilder());
		shellBuilders.put("RAxML", new RaxmlShellBuilder());
		shellBuilders.put("garli", new GarliShellBuilder());
		shellBuilders.put("mrbayes", new MrBayesShellBuilder());
		shellBuilders.put("paloverde", new PaloverdeShellBuilder());
	}
}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](WorkflowBuilder%3Faction=edit.html) - [History](WorkflowBuilder%3Faction=diff.html) - [Print](WorkflowBuilder%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:02 PM</div>

</div>