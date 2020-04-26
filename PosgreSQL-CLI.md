= native (psql) =
== General ==
Reminder: 
* every not-escaped command should end with a semicolon (;) !!
* on <code> ERROR: current transaction is aborted, commands ignored until end of transaction block <code>, you should rollback

Command list
* quit: \q
* list databases: \d
* connect: \c <DATABASE_NAME> or CONNECT <DATABASE_NAME>;
* help:
** for non-SQL command <code> \? </code> will be your guide, 
** for SQL command <code> \help </code>
* disconnect = connect to postgres database
* get version <code> SELECT version();</code>

== Hello, world ==
List
* connect to database <code> psql -U <ROLE_NAME> -d <DB_NAME> -h <HOST_NAME></code>
* check the connection <code> \conninfo </code>
* create a table (see below)
* insert some data (see below)
* query it <code> SELECT * FROM playground;</code>
* query it <code> SELECT * FROM playground WHERE color='blue';</code>

Sample table creation statement
<pre>
CREATE TABLE playground (
    equip_id serial PRIMARY KEY,
    type varchar (50) NOT NULL,
    color varchar (25) NOT NULL,
    location varchar(25) check (location in ('north', 'south', 'west', 'east', 'northeast', 'southeast', 'southwest', 'northwest')),
    install_date date
);
</pre>

Sample table data
<pre>
INSERT INTO playground (type, color, location, install_date) VALUES ('slide', 'blue', 'south', '2014-04-28');
INSERT INTO playground (type, color, location, install_date) VALUES ('swing', 'yellow', 'northwest', '2010-08-16');
</pre>


= enhanced (pgcli) =
[https://github.com/dbcli/pgcli API]
Feature:
* autocomplete