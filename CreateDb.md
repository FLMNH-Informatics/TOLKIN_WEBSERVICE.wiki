
<pre class="brush: bash">#!/bin/bash

SQL_FILE="wk.sql"

# Only postgres can run this script
if [ "$(id -nu)" != "postgres" ]; then
	echo "This script must be run by user postgres" 1&gt;&amp;2
	exit 1
fi

if [ -f $SQL_FILE ]; 
then
	dropdb workflow_db
	createdb workflow_db
	psql -d workflow_db -f $SQL_FILE
	psql -d workflow_db -c "create sequence hibernate_sequence"
else
	echo "No sql file exists."
	exit 1
fi
</pre>
