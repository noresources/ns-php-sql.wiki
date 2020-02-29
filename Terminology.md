Terminology
==================

## Data structure description

<dl>
	<dt>`DatasourceStructure`</dt>
	<dd>
		A collection of namespaces and global elements
		<dl>
			<dt>MySQL</dt>
			<dd>A connection to a MySQL server</dd>
			<dt>SQLite</dt>
			<dd>A client session with one or more attached SQLite database file</dd>
			<dt>PostgreSQL</dt>
			<dd>A connection to a Postgres server on a given Postgres database</dd>
		</dl>
	</dd>
	<dt>`NamespaceStructure`</dt>
	<dd>The SQL object which holds a collection of tables, views, indexes, functions and triggers.
		<dl>
			<dt>MySQL</dt><dd>A MySQL DATABASE or SCHEMA</dd>
	 		<dt>SQLite</dt><dd>A SQLite file</dd>
	 		<dt>PostgreSQL</dt><dd>A Postgres SCHEMA</dd>
	 	</dl>	
	 </dd>
	 <dt>`TableStructure`</dt>
	 <dd>A SQL table</dd>
	 <dt>`ColumnStructure`</dt>
	 <dd>DBMS independant table column description</dd>
</dl>

## Statements & results

<dl>
	<dt>Recordset</dt>
	<dd>A set of row, result of a data query</dd>
	<dt>Result column</dt>
	<dd>Column appearing in a data query result (Recordset)</dd>
</dl>

## DBMS

<dl>
	<dt>Connection</dt>
	<dd>A connection to a DBMS server</dd>
	<dt>Platform</dt>
	<dd>Interface between abstract API and DBMS connection</dd>
</dl>

## SQL syntax

<dl>
	<dt>Evaluable</dt>
	<dd>Anything that can be interpreter by the <code>Expression\Evaluator</code>
	<ul>
		<li>A string representing a valid expression</li>
    <li>An array representing a polish notation operation</li>
		<li>Any basic type (float, int, bool, null, ...)</li>
	</ul>
</dl>	
