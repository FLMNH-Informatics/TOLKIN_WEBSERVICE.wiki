<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Actor"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Actor.html)
*   [Edit](Actor%3Faction=edit.html)
*   [History](Actor%3Faction=diff.html)
*   [Print](Actor%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Actor

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh.db;

import java.io.Serializable;
import java.util.Date;

import javax.persistence.EmbeddedId;
import javax.persistence.Entity;
import javax.persistence.Column;
import javax.persistence.JoinColumn;
import javax.persistence.Table;
import javax.persistence.Embeddable;
import javax.persistence.ManyToOne;
import javax.persistence.AssociationOverrides;
import javax.persistence.AssociationOverride;
import javax.persistence.Transient;

@Entity
@Table(name = "actors")
@AssociationOverrides({
	@AssociationOverride(name = "primaryKey.workflow", joinColumns = @JoinColumn(name = "workflow_id"))
})
public class Actor implements Serializable {
	private static final long serialVersionUID = -9167064710217348978L;

	//Enumeration for actor status
	public enum ActorStatus {
		UNKNOWN(0),
		NOT_STARTED(1),
		PENDING(2),
		RUNNING(3),
		FINISHED(4),
		FAILED(5),
		STOPPED(6);

		private int value;

		ActorStatus(int value) { this.value = value; }

		public static ActorStatus valueOf(int value) {
			switch(value) {
				case 1 : return NOT_STARTED;
				case 2 : return PENDING;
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
				case NOT_STARTED : return "not-started";
				case RUNNING     : return "running";
				case PENDING     : return "pending";
				case FINISHED    : return "finished";
				case FAILED      : return "failed";
				case STOPPED     : return "stopped";
				default : return "unknown";
			}
		}
	}

	//Attributes
	@EmbeddedId
	private ActorPK primaryKey = new ActorPK();

	@Column(name = "num_of_cpus_needed" ,
		    nullable = false)
	private int numOfCpusNeeded;

	@Column(name = "status" , 
			columnDefinition = "integer" ,
			nullable = false)
	@org.hibernate.annotations.Type(type = "edu.ufl.flmnh.db.GenericEnumUserType" ,
		  parameters = {
			@org.hibernate.annotations.Parameter(
			  name = "enumClass" ,
			  value = "edu.ufl.flmnh.db.Actor$ActorStatus") , 
			@org.hibernate.annotations.Parameter(
			  name = "identifierMethod" ,
			  value = "toInt") ,
			@org.hibernate.annotations.Parameter(
			  name = "valueOfMethod" ,
			  value = "valueOf")
		  })
	private ActorStatus status;

	@Column(name = "input_format")
	private String inputFormat;

	@Column(name = "output_format")
	private String outputFormat;

	@Column(name = "intermediate_result")
	private String intermediateResult;

	@Column(name = "command" , 
			nullable = false)
	private String command;

	@Column(name = "starting_time")
	private Date startingTime;

	@Column(name = "finishing_time")
	private Date finishingTime;

	/*
	 * CAUTION: This inner class MUST be declared static. See this thread:
	 * https://forum.hibernate.org/viewtopic.php?f=1&t=971994&start=0
	 */
	@Embeddable
	public static class ActorPK implements Serializable {
		private static final long serialVersionUID = -8867607459733643126L;

		@ManyToOne
		private Workflow workflow;

		private String name;

		public Workflow getWorkflow() { return workflow; }
		public void setWorkflow(Workflow wf) { this.workflow = wf; }

		public String getName() { return name; }
		public void setName(String name) { this.name = name; }

	    public boolean equals(Object o) {
	        if (this == o) return true;
	        if (o == null || getClass() != o.getClass()) return false;

	        ActorPK that = (ActorPK) o;

	        if (workflow != null ? !workflow.equals(that.workflow) : that.workflow != null)
	        		return false;
	        if (name != null ? !name.equals(that.name) : that.name != null)
	            return false;

	        return true;
	    }

	    public int hashCode() {
	        int result;
	        result = (workflow != null ? workflow.hashCode() : 0);
	        result = 31 * result + (name != null ? name.hashCode() : 0);
	        return result;
	    }

	}

	//Getters&Setters
	//@EmbeddedId
	public ActorPK getPrimaryKey() { return primaryKey; }
	public void setPrimaryKey(ActorPK pk) { this.primaryKey = pk; }

	@Transient
	public Workflow getWorkflow() { return primaryKey.getWorkflow(); }
	public void setWorkflow(Workflow wf) { primaryKey.setWorkflow(wf); }

	@Transient
	public String getName() { return primaryKey.getName(); }
	public void setName(String name) { primaryKey.setName(name); }

	public int getNumOfCpusNeeded() { return numOfCpusNeeded; }
	public void setNumOfCpusNeeded(int id) { this.numOfCpusNeeded = id; }

	public ActorStatus getStatus() { return status; }
	public void setStatus(ActorStatus status) { this.status = status; }

	public String getInputFormat() { return inputFormat; }
	public void setInputFormat(String format) { this.inputFormat = format; }

	public String getOutputFormat() { return outputFormat; }
	public void setOutputFormat(String format) { this.outputFormat = format; }

	public String getIntermediateResult() { return intermediateResult; }
	public void setIntermediateResult(String result) { this.intermediateResult = result; }

	public String getCommand() { return command; }
	public void setCommand(String command) { this.command = command; }

	public Date getStartingTime() { return startingTime; }
	public void setStartingTime(Date time) { this.startingTime = time; }

	public Date getFinishingTime() { return finishingTime; }
	public void setFinishingTime(Date time) { this.finishingTime = time; }

    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;

        Actor that = (Actor) o;

        if (getPrimaryKey() != null ? 
        		!getPrimaryKey().equals(that.getPrimaryKey()) : 
        		that.getPrimaryKey() != null) 
        	return false;

        return true;
    }

    public int hashCode() {
        return getPrimaryKey() != null ? 
        		getPrimaryKey().hashCode() : 0;
    }

}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Actor%3Faction=edit.html) - [History](Actor%3Faction=diff.html) - [Print](Actor%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:11 PM</div>

</div>