<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Workflow"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Workflow.html)
*   [Edit](Workflow%3Faction=edit.html)
*   [History](Workflow%3Faction=diff.html)
*   [Print](Workflow%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Workflow

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh.db;

import java.io.Serializable;
import java.util.Date;
import java.util.List;
import java.util.ArrayList;

import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.Id;
import javax.persistence.Column;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Table;
import javax.persistence.OneToMany;
import javax.persistence.JoinColumn;

import org.hibernate.annotations.Type;
import org.hibernate.annotations.Parameter;

@Entity
@Table(name = "workflows")
public class Workflow implements Serializable {
	/**
	 * Auto-generated serial version uid.
	 */
	private static final long serialVersionUID = -901410350112346762L;

	//Enumeration for workflow status
	public enum WorkflowStatus {
		UNKNOWN(0),           // Unknown status, error.
		NOT_STARTED(1),       // Just generated and not started.
		FAILED_TO_START(2),   // Failed to start, waiting for next try.
		RUNNING(3),           // Is running.
		FINISHED(4),          // Finished successfully.
		FAILED(5),            // Failed, because failed to start too many times, 
		                      // or error happens during running.
		STOPPED(6);           // Stopped by user.

		private int value;

		WorkflowStatus(int value) {
			this.value = value;
		}

		public static WorkflowStatus valueOf(int value) {
			switch(value) {
				case 1 : return NOT_STARTED;
				case 2 : return FAILED_TO_START;
				case 3 : return RUNNING;
				case 4 : return FINISHED;
				case 5 : return FAILED;
				case 6 : return STOPPED;
				default : return UNKNOWN;
			}
		}

		public int toInt() {
			return value;
		}

		public String toString() {
			switch(this) {
				case NOT_STARTED     : return "not-started";
				case FAILED_TO_START : return "failed-to-start";
				case RUNNING         : return "running";
				case FINISHED        : return "finished";
				case FAILED          : return "failed";
				case STOPPED         : return "stopped";
				default : return "unknown";
			}
		}
	}

	//Enumeration for director
	public enum Director {
		UNKNOWN(0),
		SDF(1),
		DDF(2),
		PN(3);

		private int value;

		Director(int value) {
			this.value = value;
		}

		public static Director valueOf(int value) {
			switch(value) {
				case 1 : return SDF;
				case 2 : return DDF;
				case 3 : return PN;
				default : return UNKNOWN;
			}
		}

		public int toInt() {
			return value;
		}

		public String toString() {
			switch(this) {
				case SDF : return "SDF";
				case DDF : return "DDF";
				case PN  : return "PN";
				default : return "unknown";
			}
		}
	}

	// Attributes
	@Id
	@Column(name = "id" , nullable = false)
	@GeneratedValue(strategy = GenerationType.AUTO)
	private Long id;

	@Column(name = "name" , nullable = false)
	private String name;

	@Column(name = "content" , nullable = false)
	private String content;

	@Column(name = "kepler_file_name" , nullable = false)
	private String keplerFileName;

	@Column(name = "input_dir")
	private String inputDir;

	@Column(name = "root_working_dir" , nullable = false)
	private String rootWorkingDir;

	@Column(name = "status" , 
			columnDefinition = "integer" ,
			nullable = false)
	@Type(type = "edu.ufl.flmnh.db.GenericEnumUserType" ,
		  parameters = {
			@Parameter(
			  name = "enumClass" ,
			  value = "edu.ufl.flmnh.db.Workflow$WorkflowStatus") , 
			@Parameter(
			  name = "identifierMethod" ,
			  value = "toInt") ,
			@Parameter(
			  name = "valueOfMethod" ,
			  value = "valueOf")
		  })
	private WorkflowStatus status;

	@Column(name = "owner" , nullable = false)
	private String owner;

	@Column(name = "director" , 
			columnDefinition = "integer" ,
			nullable = false)
	@Type(type = "edu.ufl.flmnh.db.GenericEnumUserType" ,
		  parameters = {
			@Parameter(
			  name = "enumClass" ,
			  value = "edu.ufl.flmnh.db.Workflow$Director") , 
			@Parameter(
			  name = "identifierMethod" ,
			  value = "toInt") ,
			@Parameter(
			  name = "valueOfMethod" ,
			  value = "valueOf")
		  })
	private Director director;

	@Column(name = "creating_time" , nullable = false)
	private Date creatingTime;

	@Column(name = "starting_time")
	private Date startingTime;

	@Column(name = "finishing_time")
	private Date finishingTime;

	@OneToMany(fetch = FetchType.LAZY , mappedBy = "primaryKey.workflow" )
	private List<Actor> allActors = new ArrayList<Actor>();

	public Workflow() { }

	public List<Actor> getAllActors() { return allActors; }
	public void setAllActors(List<Actor> actors) { this.allActors = actors; }

	//Getters&Setters
	public Long getId() { return id; }

	public String getName() { return name; }
	public void setName(String name) { this.name = name; }

	public String getContent() { return content; }
	public void setContent(String content) { this.content = content; }

	public String getKeplerFileName() { return keplerFileName; }
	public void setKeplerFileName(String fileName) {this.keplerFileName = fileName; }

	public String getInputDir() { return inputDir; }
	public void setInputDir(String inputDir) { this.inputDir = inputDir; }

	public String getRootWorkingDir() { return rootWorkingDir; }
	public void setRootWorkingDir(String rootWorkingDir) { this.rootWorkingDir = rootWorkingDir; }

	public WorkflowStatus getStatus() { return status; }
	public void setStatus(WorkflowStatus status) { this.status = status; }

	public String getOwner() { return owner; }
	public void setOwner(String owner) { this.owner = owner; }

	public Director getDirector() { return director; }
	public void setDirector(Director director) { this.director = director; }

	public Date getCreatingTime() { return creatingTime; }
	public void setCreatingTime(Date time) { this.creatingTime = time; }

	public Date getStartingTime() { return startingTime; }
	public void setStartingTime(Date time) { this.startingTime = time; }

	public Date getFinishingTime() { return finishingTime; }
	public void setFinishingTime(Date time) { this.finishingTime = time; }
}

</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Workflow%3Faction=edit.html) - [History](Workflow%3Faction=diff.html) - [Print](Workflow%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:13 PM</div>

</div>