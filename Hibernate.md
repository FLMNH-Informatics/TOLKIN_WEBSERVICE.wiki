
<pre class="brush: xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;!DOCTYPE hibernate-configuration PUBLIC
		"-//Hibernate/Hibernate Configuration DTD 3.0//EN"
		"http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd"&gt;
&lt;hibernate-configuration&gt;
    &lt;session-factory&gt;
        &lt;property name="hibernate.connection.driver_class"&gt;org.postgresql.Driver&lt;/property&gt;
        &lt;property name="hibernate.connection.url"&gt;jdbc:postgresql://localhost/workflow_db&lt;/property&gt;
        &lt;property name="hibernate.connection.username"&gt;postgres&lt;/property&gt;
        &lt;property name="hibernate.dialect"&gt;org.hibernate.dialect.PostgreSQLDialect&lt;/property&gt;
        &lt;!-- JDBC connection pool (use the built-in) --&gt;
		&lt;property name="connection.pool_size"&gt;1&lt;/property&gt;

		&lt;!-- Echo all executed SQL to stdout --&gt;
		&lt;property name="show_sql"&gt;true&lt;/property&gt;
		&lt;property name="format_sql"&gt;true&lt;/property&gt;
		&lt;property name="current_session_context_class"&gt;thread&lt;/property&gt;
		&lt;property name="hibernate.transaction.factory_class"&gt;org.hibernate.transaction.JDBCTransactionFactory&lt;/property&gt;
		&lt;mapping class="edu.ufl.flmnh.db.Workflow"/&gt;
		&lt;mapping class="edu.ufl.flmnh.db.Actor"/&gt;
		&lt;mapping class="edu.ufl.flmnh.db.WebServiceSession"/&gt;
    &lt;/session-factory&gt;
&lt;/hibernate-configuration&gt;
</pre>
