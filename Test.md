<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Test"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Test.html)
*   [Edit](Test%3Faction=edit.html)
*   [History](Test%3Faction=diff.html)
*   [Print](Test%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Test

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh.db;

import java.util.UUID;
import java.util.Date;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;

import edu.ufl.flmnh.db.Actor.ActorStatus;
import edu.ufl.flmnh.db.Workflow.Director;
import edu.ufl.flmnh.db.Workflow.WorkflowStatus;

public class Test {

	public static void main(String[] args) {
		SessionFactory fac = HibernateUtil.getSessionFactory();
		Session session = fac.getCurrentSession();
		Transaction transaction = session.beginTransaction();

		Workflow wf = new Workflow();
		wf.setContent("example workflow");
		wf.setStatus(WorkflowStatus.NOT_STARTED);
		wf.setDirector(Director.DDF);
		Actor a = new Actor();
		a.setName("raxml1");
		a.setStatus(ActorStatus.NOT_STARTED);
		a.setWorkflow(wf);
		WebServiceSession s = new WebServiceSession();
		s.setOwner("zhj");
		s.setToken(UUID.randomUUID());
		s.setStartingTime(new Date());
		session.save(wf);
		session.save(a);
		session.save(s);
		transaction.commit();
		System.out.println("record inserted!");
		//session.close();
	}
}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Test%3Faction=edit.html) - [History](Test%3Faction=diff.html) - [Print](Test%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:12 PM</div>

</div>