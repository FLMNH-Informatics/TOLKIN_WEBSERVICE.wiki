<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Hibernate"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Hibernate.html)
*   [Edit](Hibernate%3Faction=edit.html)
*   [History](Hibernate%3Faction=diff.html)
*   [Print](Hibernate%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Hibernate

</div>

<div id="wikitext">

<pre class="brush: xml"><?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
		"-//Hibernate/Hibernate Configuration DTD 3.0//EN"
		"http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
    <session-factory>
        <property name="hibernate.connection.driver_class">org.postgresql.Driver</property>
        <property name="hibernate.connection.url">jdbc:postgresql://localhost/workflow_db</property>
        <property name="hibernate.connection.username">postgres</property>
        <property name="hibernate.dialect">org.hibernate.dialect.PostgreSQLDialect</property>
        <!-- JDBC connection pool (use the built-in) -->
		<property name="connection.pool_size">1</property>

		<!-- Echo all executed SQL to stdout -->
		<property name="show_sql">true</property>
		<property name="format_sql">true</property>
		<property name="current_session_context_class">thread</property>
		<property name="hibernate.transaction.factory_class">org.hibernate.transaction.JDBCTransactionFactory</property>
		<mapping class="edu.ufl.flmnh.db.Workflow"/>
		<mapping class="edu.ufl.flmnh.db.Actor"/>
		<mapping class="edu.ufl.flmnh.db.WebServiceSession"/>
    </session-factory>
</hibernate-configuration>
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Hibernate%3Faction=edit.html) - [History](Hibernate%3Faction=diff.html) - [Print](Hibernate%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:15 PM</div>

</div>