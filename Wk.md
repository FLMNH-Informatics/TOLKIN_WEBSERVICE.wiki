<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.Wk"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](Wk.html)
*   [Edit](Wk%3Faction=edit.html)
*   [History](Wk%3Faction=diff.html)
*   [Print](Wk%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# Wk

</div>

<div id="wikitext">

<pre class="brush: sql">CREATE TYPE workflow_status AS ENUM ('not-started' , 'failed-to-start' , 'running' , 'stopped', 'finished' , 'failed');
CREATE TYPE workflow_director AS ENUM ('SDF' , 'DDF' , 'PN');

CREATE TABLE workflows (
	id BIGSERIAL PRIMARY KEY,
	name character varying NOT NULL,              -- Name of the abstract workflow
	content character varying NOT NULL,           -- XML representation of the abstract workflow
	kepler_file_name character varying NOT NULL,  -- Disk file name of the corresponding Kepler workflow
	input_dir character varying,
	root_working_dir character varying NOT NULL,  -- Root working directory in HPC 
	status integer DEFAULT 1 NOT NULL,            -- Should be workflow_status, but doesn't know how to do it in hibernate
	owner character varying NOT NULL,             -- Owner of the workflow
	director character varying NOT NULL,          -- Should be workflow_director
	creating_time timestamp NOT NULL,
	starting_time timestamp,
	finishing_time timestamp
);
ALTER TABLE public.workflows OWNER TO postgres;

CREATE TABLE sessions (
	token character varying PRIMARY KEY,          -- 128-bit UUID representing the current session
	owner character varying NOT NULL,             -- owner of the current session
	starting_time timestamp NOT NULL
);
ALTER TABLE public.sessions OWNER TO postgres;

CREATE TYPE actor_status AS ENUM ('not-started' , 'pending' , 'running' , 'finished' , 'failed');

CREATE TABLE actors (
	workflow_id BIGINT REFERENCES workflows (id) ON DELETE CASCADE,
	name character varying NOT NULL,
	num_of_CPUs_needed integer DEFAULT 1 NOT NULL,
	status integer DEFAULT 1 NOT NULL,             --Should be actor_status
	working_dir character varying NOT NULL,
	input_format character varying,
	output_format character varying,
	intermediate_result character varying,         -- Disk file name of the intermediate results, usually an archive file.
						                           -- Will be deleted when actor has finished running for a long time.
	command character varying NOT NULL,            -- Command run on the HPC when this actor is run.
--	kill_command character varying,                -- Command to run if this actor must be stopped.
	starting_time timestamp,
	finishing_time timestamp,
	PRIMARY KEY (workflow_id , name)
);
ALTER TABLE public.actors OWNER TO postgres;
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](Wk%3Faction=edit.html) - [History](Wk%3Faction=diff.html) - [Print](Wk%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 03:54 PM</div>

</div>