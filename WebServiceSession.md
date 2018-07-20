<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.WebServiceSession"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](WebServiceSession.html)
*   [Edit](WebServiceSession%3Faction=edit.html)
*   [History](WebServiceSession%3Faction=diff.html)
*   [Print](WebServiceSession%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# WebServiceSession

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh.db;

import java.io.Serializable;
import java.util.Date;
import java.util.UUID;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

import org.hibernate.annotations.Type;

@Entity
@Table(name = "sessions")
public class WebServiceSession implements Serializable {

	private static final long serialVersionUID = -1087077839483529571L;

	public WebServiceSession() { }

	//Attributes
	@Id
	@Column(name = "token" , columnDefinition = "uuid" , nullable = false)
	@Type(type = "edu.ufl.flmnh.db.UUIDUserType")
	private UUID token;

	@Column(name = "owner" , nullable = false)
	private String owner;

	@Column(name = "starting_time" , nullable = false)
	private Date startingTime;

	//Getters&Setters
	public UUID getToken() { return token; }
	public void setToken(UUID token) { this.token = token; }

	public String getOwner() { return owner; }
	public void setOwner(String owner) { this.owner = owner; }

	public Date getStartingTime() { return startingTime; }
	public void setStartingTime(Date time) { this.startingTime = time; }

}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](WebServiceSession%3Faction=edit.html) - [History](WebServiceSession%3Faction=diff.html) - [Print](WebServiceSession%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:13 PM</div>

</div>