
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
