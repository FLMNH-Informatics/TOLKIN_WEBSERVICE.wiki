<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.WorkflowManager"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](WorkflowManager.html)
*   [Edit](WorkflowManager%3Faction=edit.html)
*   [History](WorkflowManager%3Faction=diff.html)
*   [Print](WorkflowManager%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# WorkflowManager

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.io.StringReader;
import java.util.Date;
import java.util.List;
import java.util.ListIterator;
import java.util.Properties;
import java.util.Random;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import javax.activation.DataHandler;
import javax.xml.XMLConstants;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import javax.xml.transform.dom.DOMSource;
import javax.xml.validation.SchemaFactory;
import javax.xml.validation.Validator;

import org.apache.axis2.context.MessageContext;
import org.apache.log4j.Logger;
import org.hibernate.Transaction;
import org.hibernate.criterion.Restrictions;
import org.jdom.Document;
import org.jdom.Element;
import org.jdom.Namespace;
import org.jdom.input.DOMBuilder;

import org.tolkin.awf.InternalServerFault;
import org.tolkin.awf.ParseFault;
import org.tolkin.awf.WorkflowValidationFault;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import com.jcraft.jsch.Channel;
import com.jcraft.jsch.ChannelExec;
import com.jcraft.jsch.JSch;
import com.jcraft.jsch.JSchException;
import com.jcraft.jsch.Session;
import com.jcraft.jsch.UserInfo;

import edu.ufl.flmnh.db.Actor;
import edu.ufl.flmnh.db.HibernateUtil;
import edu.ufl.flmnh.db.Workflow;
import edu.ufl.flmnh.db.Actor.ActorStatus;
import edu.ufl.flmnh.db.Workflow.WorkflowStatus;

/*
 * This class contains all the odds and ends of workflow related issues. 
 * It is a singleton and the only instance should be fetch from the static 
 * getWorkflowManager method.
 */
public class WorkflowManager {

	private static Logger log;

	// The only instance of this class.
	private static WorkflowManager manager = new WorkflowManager();

	/* XML-Schema based validator for abstract workflow. */
	private static Validator awfValidator;

	/* The builder that is in charge of building Kepler workflows. */
	private static WorkflowBuilder wfBuilder = new WorkflowBuilder();

	private static DOMBuilder domBuilder = new DOMBuilder();
	private static DocumentBuilder docBuilder;
	public static Namespace awdNamespace = Namespace.getNamespace(
			"awd", "http://tolkin.org/awf/definition");

	/* SSH session for coping files to HPC. */
	private static JSch jsch = null;
	private static Session sshSession = null;

	/* Time for a failed to start workflow to be eligible for retrying: 2 days. */
	private static long FAILED_TO_START_WORKFLOW_LIFE_TIME = 2*24*60*60*1000;
	private static int DEFAULT_RANDOM_FILE_NAME_LENGTH = 20;

	/* URI and login user of the HPC backend machine. */
	private static String hpcUrl;
	private static String hpcUser;

	/* 
	 * Private key that we use to connect HPC. An empty passphrase will   
	 * be used to avoid prompting from terminal.
	 */
	private static String privateKey;

	/* Directory on the HPC where all workflow working directories are located. */
	private static String rootWorkingDir;

	/* Local directory where XML files of generated Kepler workflow are saved. */
	private static String keplerWorkflowDir;

	/* Local directory where all input files are saved. */
	private static String rootInputDir;

	/* 
	 * An executor that runs newly created workflows. Threads in this ExecutorService
	 * will die after 60 seconds when no new tasks are submitted so we don't need to 
	 * care about the annoying issue of shutting down them.
	 */
	private static ExecutorService exec = Executors.newCachedThreadPool();

	static {
		log = Logger.getLogger(WorkflowManager.class);

		try {
			docBuilder = DocumentBuilderFactory.newInstance().newDocumentBuilder();
		} catch (ParserConfigurationException e) {
			throw new ExceptionInInitializerError(
					"Can't initialize DOM builder: " + e.getMessage());
		}

		Properties props = new Properties();
		try {
			props.load(new FileInputStream(
					"/Users/haijun/Documents/tolkinws.properties"));
		} catch (Exception e) {
			log.error("Can't find TOLKIN property file.");
			throw new ExceptionInInitializerError(e);
		}

		String schemaLocation = props.getProperty("schemaLocation");
		if(schemaLocation == null) {
			log.error("Can't find directory for XML Schema files.");
			throw new ExceptionInInitializerError("Can't find XML Schema files");
		}

		SchemaFactory sf = SchemaFactory.newInstance(
				XMLConstants.W3C_XML_SCHEMA_NS_URI);
		File awfSchemaFile = new File(schemaLocation + File.separator +
				"awf_awf.xsd");
		try {
			awfValidator = sf.newSchema(awfSchemaFile).newValidator();
		} catch (SAXException e) {
			log.error("Can't read and parse XML schema file for abstract workflows.");
			throw new ExceptionInInitializerError(e);
		}

		hpcUrl = props.getProperty("hpcUrl");
		hpcUser = props.getProperty("hpcUser");
		privateKey = props.getProperty("privateKey");
		rootWorkingDir = props.getProperty("rootWorkingDir");
		keplerWorkflowDir = props.getProperty("keplerWorkflowDir");
		rootInputDir = props.getProperty("rootInputDir");

		if(hpcUrl == null || hpcUser == null || privateKey == null || 
				rootWorkingDir == null || keplerWorkflowDir == null || 
				rootInputDir == null) {
			log.error("Can't read one of hpcUrl, hpcUser, privateKey, " + 
					"rootWorkingDir, keplerWorkflowDir and rootInputDir.");
			throw new ExceptionInInitializerError("Can't read startup parameters.");
		}
	}

	/*
	 * Constructors are prohibited from being invoked.
	 */
	private WorkflowManager() { }

	/*
	 * Return the very only instance of this class.
	 */
	public static WorkflowManager getInstance() {
		return manager;
	}

	/*
	 * Verify the abstract workflow conforms to a given group of constraints. The
	 * incomingContext is used to verify that necessary input files are attached.
	 */
	public void verifyWorkflow(org.w3c.dom.Document awfDoc , String user , 
			MessageContext incomingContext) 
		throws WorkflowValidationFault {
		//TODO Implement me!

		//Step 0: verify the owner of this workflow is user. A malicious user 
		//might send an abstract workflow and specify the owner as someone else. 
		//This is absolutely not allowed.
	}

	/*
	 * Validate the XML representation of the abstract workflow according to
	 * the XML-Schema of abstract workflow.
	 */
	public void validateWorkflow(org.w3c.dom.Document awfDoc)
		throws InternalServerFault, ParseFault{
		if(awfValidator == null) {
			log.error("XML schema validator for abstract workflow " +
					"is not properly initialized.");
			throw new InternalServerFault("Server fault, please access later.");
		}

		try {
			awfValidator.validate(new DOMSource(awfDoc));
		} catch (Exception e) {
			throw new ParseFault("Bad abstract workflow: " + e.getMessage());
		}
	}

	/*
	 * Stop the execution of an workflow. Status of the stopped workflow and its 
	 * actors is set to stopped. However, the workflow is still kept in the database 
	 * and can serve as a template for a resubmitted workflow.
	 * 
	 * Note: This method must be called from within an active Hibernate transaction.
	 */
	public void stopWorkflow(Workflow wf , org.hibernate.Session s) {
		WorkflowStatus status = wf.getStatus();
		if(status == WorkflowStatus.FAILED || 
				status == WorkflowStatus.FINISHED ||
				status == WorkflowStatus.STOPPED) {
			//If the status of the workflow is one of failed, finished or stopped,
			//nothing needs to do.
			return;
		} else {
			wf.setStatus(WorkflowStatus.STOPPED);
			s.save(wf);
			stopPrograms(wf.getId());
		}	
	}

	/*
	 * Delete a workflow from the system. If the workflow to be deleted is being 
	 * executed it will be stopped first. Database rows for the workflow and its 
	 * actors are evicted.
	 * 
	 * Note: This method should be called from within an active Hibernate transaction.
	 */
	public void deleteWorkflow(Workflow wf , org.hibernate.Session s) {
		//Since it doen't matter whether the workflow is running, we always invoke
		//this method before deleting the workflow.
		stopPrograms(wf.getId());
		s.delete(wf);
	}

	/*
	 * Wrapper for a native C program which stops running programs belonging to 
	 * the specified workflow.
	 */
	private void stopPrograms(long wfId) {
		try {
			Runtime.getRuntime().exec("wfmgd --stop_workflow " + wfId);
		} catch (IOException impossible) {
			/* No IO is involved so it's impossible to reach here. */
		}
	}

	/*
	 * Build a Kepler workflow based on an abstract workflow. Before being used
	 * for Kepler workflow building, the abstract workflow must be validated and
	 * verified.
	 */
	public Workflow buildKeplerWorkflow(org.w3c.dom.Document awfDoc , 
			MessageContext incomingContext) 
		throws ParseFault {
		try {
			String inputDir = rootInputDir + File.separator + 
				getRandomFileName(DEFAULT_RANDOM_FILE_NAME_LENGTH);
			downloadInputFiles(inputDir , awfDoc , incomingContext);

			return wfBuilder.build(inputDir ,
				rootWorkingDir + File.separator + 
				getRandomFileName(DEFAULT_RANDOM_FILE_NAME_LENGTH) , 
				keplerWorkflowDir + File.separator + 
				getRandomFileName(DEFAULT_RANDOM_FILE_NAME_LENGTH) + ".xml", 
				awfDoc);
		} catch (Exception e) {
			throw new ParseFault("Can't generate a Kepler workflow: " + 
					e.getMessage());
		}
	}

	/*
	 * Download all needed input files, either from SOAP attachments, or directly
	 * from the abstract workflow itself (that is, the value of the input is  
	 * embedded in the abstract workflow), into the workflow input directory.
	 */
	private void downloadInputFiles(String inputDir , org.w3c.dom.Document awf , 
			MessageContext incomingContext) 
		throws InternalServerFault , WorkflowValidationFault {
		Document awfDoc = domBuilder.build(awf);
		Element root = awfDoc.getRootElement();
		List actors = root.getChildren("actor", awdNamespace);

		if(!(new File(inputDir).mkdirs())) { //Parent directory will also be created
			log.error("Can't create directory in the server.");
			throw new InternalServerFault(
					"Server fault, please access later.");
		}

		for(Object o1 : actors) {
			Element actor = (Element)o1;
			List inputs = actor.getChildren("input" , awdNamespace);
			for(Object o2 : inputs) {
				Element input = (Element)o2;
				Element value = input.getChild("value" , awdNamespace);
				String inputFileName = actor.getAttributeValue("name") + 
					"." + input.getAttributeValue("name");
				FileOutputStream fos = null;
				try {
					fos = new FileOutputStream(inputDir + 
							File.separator + inputFileName);
					if(value == null) { // Input comes from SOAP attachment.
						DataHandler handler = incomingContext.
							getAttachment(inputFileName);
						if(handler == null) 
							throw new WorkflowValidationFault("An attachment " +
									"with content id " + inputFileName + 
									" is required but not attached.");
						handler.writeTo(fos);
					} else { // Input is directly embedded.
						fos.write(value.getText().getBytes());
					}
				} catch (IOException e) {
					throw new InternalServerFault(
							"Server fault, please access later.");
				} finally {
					if(fos != null)
						try { 
							fos.close(); 
						} catch (IOException e) { 
							log.error("Failed to close an open file.");
						}
				}
			}
		}
	}

	/*
	 * Run a successfully built workflow.
	 * If it fails to run the Kepler workflow, it set the status of the workflow to 
	 * fail-to-start. If the workflow fails several times, its status will be changed to
	 * failed.
	 * Note: Don't pass a Hibernate managed Workflow object to this method, pass the 
	 * id and let the running thread load the Workflow object from db instead. Hibernate
	 * will do some session related lazy initialization, which is quite hard to make
	 * work across thread boundaries.
	 */
	public void runKeplerWorkflow(final long wfId) {
		exec.execute(new Runnable() {
			public void run() {
				Workflow wf = null;
				/* Reload the workflow object from db. */
				Transaction transaction = null;
				org.hibernate.Session session = null;
				try {
					session = HibernateUtil.getSessionFactory().getCurrentSession();
					transaction = session.beginTransaction();
					List workflows = session
						.createCriteria(Workflow.class)
						.add(Restrictions.eq("id" , new Long(wfId)))
						.list();
					if(workflows.size() == 0) {
						log.error("Try to run a workflow with id " + wfId + 
								", which can't be found in the database");
						return;
					}
					wf = (Workflow)workflows.get(0);
					transaction.commit();
				} catch (RuntimeException e) {
					if(transaction != null)
						transaction.rollback();
					log.error("Database failed when accessing workflows table.");
				}

				try {
					if(uploadFiles(wf.getInputDir() , wf.getRootWorkingDir())) {
						/*
						 * It is SAFE to run multiple workflows concurrently. Actors
						 * in these workflows will contend for CPUs, which is properly
						 * synchronized in the daemon program.
						 */
						String command = "java ";
						Runtime.getRuntime().exec(command);
						wf.setStatus(WorkflowStatus.RUNNING);
					}
				} catch (Exception e) {
					// Do nothing except logging.
					log.info("Failed to upload incoming files to HPC. ");
				} finally {
					/*
					 * Don't check whether the status of the workflow is RUNNING
					 * here. If this thread is switched out and the workflow it 
					 * starts runs fast enough its status might have changed. Checking 
					 * whether its status is still one of NOT_STARTED and 
					 * FAILED_TO_START is guaranteed to be correct.
					 */
					if(wf.getStatus() == WorkflowStatus.NOT_STARTED || 
							wf.getStatus() == WorkflowStatus.FAILED_TO_START) {
						if(new Date().after(new Date(wf.getCreatingTime().getTime() + 
								FAILED_TO_START_WORKFLOW_LIFE_TIME)))
							wf.setStatus(WorkflowStatus.FAILED);
						else
							wf.setStatus(WorkflowStatus.FAILED_TO_START);
					}
				}

				/*
				 * Update workflow status in another session.
				 */
				try {
					session = HibernateUtil.getSessionFactory().getCurrentSession();
					transaction = session.beginTransaction();
					session.update(wf);
					transaction.commit();
				} catch (RuntimeException e) {
					if(transaction != null)
						transaction.rollback();
					log.error("Database failed when accessing workflows table.");
				}
			}
		});
	}

	/*
	 * Upload all files in the input directory, if any, to the target directory 
	 * in HPC.
	 * Note: It might be better to call a script.
	 */
	private boolean uploadFiles(String srcDir , String targetDir) 
		throws JSchException , IOException {
		InputStream is = null;
		OutputStream os = null;
		FileInputStream fis = null;

		try {
			if( sshSession == null || !sshSession.isConnected() )
				_establishSSHSession();
			Channel channel = sshSession.openChannel("exec");
			byte[] buffer = new byte[1024];

			String cmd = "mkdir -p " + targetDir;
			((ChannelExec)channel).setCommand(cmd);
			// Wait 10 seconds until connection is established.
			channel.connect(10000);
			// Wait 10 seconds to check if we get a 0 exit status back.
			int tryClosed = 10;
			while( --tryClosed >= 0 ) {
				if( channel.isClosed() ) {
					if ( channel.getExitStatus() != 0 ) return false;
					else break;
				}
				try { Thread.sleep(10000); } 
				catch (InterruptedException e) { }
			}
			channel.disconnect();

			File[] files = new File(srcDir).listFiles();
			int len;
			if( files != null) {
				for(int i = 0 ; i < files.length ; i++) {
					cmd = "scp -p -t " + targetDir + 
						  "/" + files[i].getName();
					channel = sshSession.openChannel("exec");
					((ChannelExec)channel).setCommand(cmd);
					is = channel.getInputStream();
					os = channel.getOutputStream();
					channel.connect(10000);
					if( is.read() != 0 )
						return false;
					cmd = "C0644 " + files[i].length() + " " + 
						  files[i].getName() + "\n";
					os.write(cmd.getBytes());
					os.flush();
					if( is.read() != 0 )
						return false;
					fis = new FileInputStream(files[i]);
					while(true) {
						len = fis.read(buffer , 0 , buffer.length);
						if( len <= 0 ) break;
						os.write(buffer , 0 , len);
					}
					buffer[0] = 0;
					os.write(buffer , 0 , 1);
					os.flush();
					if( is.read() != 0 )
						return false;
					is.close();
					os.close();
					fis.close();
					channel.disconnect();
				}		
			}
			return true;
		} finally {
			if(is != null) is.close();
			if(os != null) os.close();
			if(fis != null) fis.close();
		}
	}

	/*
	 * Attach result of an actor to the outcoming message, if any.
	 */
	public boolean attachResult(Actor actor , MessageContext outMC) {
		//TODO: Implement me!
		return true;
	}

	/*
	 * Duplicate an already existing workflow. 
	 * 
	 * Note: This method must be run from within an active Hibernate transaction.
	 */
	public Workflow duplicateWorkflow(Workflow wf , org.hibernate.Session s , 
			MessageContext incomingContext) 
		throws WorkflowValidationFault , InternalServerFault {
		String inputDir = rootInputDir + File.separator + 
				getRandomFileName(DEFAULT_RANDOM_FILE_NAME_LENGTH);

		org.w3c.dom.Document awfDoc;
		try {
			awfDoc = docBuilder.parse(
					new InputSource(new StringReader(wf.getContent())));
		} catch (Exception e) {
			log.error("Can't parse an already existing workflow.");
			throw new InternalServerFault(
					"Server fault, please access later.");
		}
		downloadInputFiles(inputDir , awfDoc , incomingContext);

		Workflow dupWf = new Workflow();
		dupWf.setContent(wf.getContent());
		dupWf.setCreatingTime(new Date());
		dupWf.setDirector(wf.getDirector());
		dupWf.setFinishingTime(null);
		dupWf.setInputDir(inputDir);
		//The duplicated workflow shares the Kepler workflow file with the
		//original one because they are identical.
		dupWf.setKeplerFileName(wf.getKeplerFileName());
		dupWf.setName(wf.getName() + "_dup" + 
				getRandomFileName(2));
		dupWf.setOwner(wf.getOwner());
		dupWf.setRootWorkingDir(rootWorkingDir + File.separator + 
				getRandomFileName(DEFAULT_RANDOM_FILE_NAME_LENGTH));
		dupWf.setStartingTime(null);
		dupWf.setStatus(WorkflowStatus.NOT_STARTED);
		s.save(dupWf);

		//Duplicate actors.
		List actors = s
			.createCriteria(Actor.class)
			.add(Restrictions.eq("primaryKey.workflow", wf))
			.list();
		for(ListIterator li = actors.listIterator() ; li.hasNext() ; ) {
			Actor actor = (Actor)li.next();
			Actor dupActor = new Actor();
			dupActor.setCommand(actor.getCommand());
			dupActor.setFinishingTime(null);
			dupActor.setInputFormat(actor.getInputFormat());
			dupActor.setIntermediateResult(null);
			dupActor.setName(actor.getName());
			dupActor.setNumOfCpusNeeded(actor.getNumOfCpusNeeded());
			dupActor.setOutputFormat(actor.getOutputFormat());
			dupActor.setStartingTime(null);
			dupActor.setStatus(ActorStatus.NOT_STARTED);
			dupActor.setWorkflow(wf);
			s.save(dupActor);
		}

		return dupWf;
	}

	/*
	 * Establish a SSH session with HPC.
	 */
	private void _establishSSHSession() throws JSchException {
		// If we still have the old session connected, disconnect it.
		if( sshSession != null && sshSession.isConnected() )
			sshSession.disconnect();

		jsch = new JSch();
		jsch.addIdentity(privateKey);
		sshSession = jsch.getSession(hpcUser , hpcUrl , 22);
		sshSession.setUserInfo(new UserInfo() {
			/* An empty passphrase is chosen. */
			public String getPassphrase() { return ""; }

			/* No password is needed. */
			public String getPassword() { return null; }

			/* Always correct. */
			public boolean promptPassphrase(String arg0) { return true; }

			/* Always correct. */
			public boolean promptPassword(String arg0) { return true; }

			/* Always continuing. */
			public boolean promptYesNo(String arg0) { return true; }

			/* Don't care about this message. */
			public void showMessage(String arg0) { }	
		});
		sshSession.connect();		
	}

	/*
	 * Generate a random file name.
	 */
	private String getRandomFileName(int length) {
		Random generator = new Random();
		StringBuilder builder = new StringBuilder();

		for(int i = 0 ; i < length ; i++)
			builder.append(letters[generator.nextInt(letters.length)]);

		return builder.toString();
	}

	// Letters that will be used in a random file name.
	private static final char[] letters = {'a' , 'b' , 'c' , 'd' , 'e' , 'f' , 'g' ,  
			 'h' , 'i' , 'j' , 'k' , 'l' , 'm' , 'n' , 'o' , 'p' , 'q' , 'r' , 's' , 
			 't' , 'u' , 'v' , 'w' , 'x' , 'y' , 'z' , 'A' , 'B' , 'C' , 'D' , 'E' , 
			 'F' , 'G' , 'H' , 'I' , 'J' , 'K' , 'L' , 'M' , 'N' , 'O' , 'P' , 'Q' , 
			 'R' , 'S' , 'T' , 'U' , 'V' , 'W' , 'X' , 'Y' , 'Z' , '_' , '1' , '2' , 
			 '3' , '4' , '5' , '6' , '7' , '8' , '9' , '0'};
}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](WorkflowManager%3Faction=edit.html) - [History](WorkflowManager%3Faction=diff.html) - [Print](WorkflowManager%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:01 PM</div>

</div>