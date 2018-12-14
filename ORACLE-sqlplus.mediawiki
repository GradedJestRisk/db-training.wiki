
=SQLPLUS=

==Connexion preferences==
Stored in login.sql, located in $ORACLE_HOME/sqlplus/admin.
<pre>
define _editor=vi
set serveroutput on size 1000000
set trimspool on
set long 5000
set linesize 100
set pagesize 9999
column plan_plus_exp format a80
set sqlprompt '&_user.@&_connect_identifier.> '
</pre>

==HelloWorld==

Bash script
<pre>
sqlplus <USER> @<SQL_SCRIPT_DIR>/<SQL_SCRIPT_NAME> 2>&1 >> <LOG_FILE>
</pre>

SQLplus script
<pre>
/* Display results page by page */
SET NEWPAGE 0

/* Query parameter */
/* 0: Display ALL results of a query */
SET PAGESIZE 0
/* OFF: Supress sending column header of a query to the output */ */
SET HEADING OFF
/* OFF: Supress sending number of records affected to the output */
SET FEED OFF

/* Command parameter */
/* OFF: Supress sending command to the output */
SET ECHO OFF
/* OFF: Supress sending output of @commands to the output */ 
SET TERM OFF
/* OFF: Suppress sending output of DBMS_OUTPUT.PUT_LINE command to the output */
SET SERVEROUTPUT ON
      
DECLARE
    -- 
   sentence VARCHAR2(30) := 'Hello, world!';
   --
BEGIN
   --
   dbms_output.put_line(sentence);
   --   
EXCEPTION
   WHEN OTHERS THEN
      RAISE;
   --
END;
/

EXIT

</pre>
==Connection==

Connect to a schema: CONNECT <USER>/<PASSWORD>
Connect to an OS-based user: CONNECT /
Connect as SYSTEM, with SYSDBA privileges, while logged as root: 
<pre>
sqlplus / AS sysdba 
+ identify as SYSTEM
</pre>

Set value of a parameter: SET <PARAMETER>=<VALUE>
Show value of a parameter: SHOW <PARAMETER>

Enable terminal output
<pre>
SET SERVEROUTPUT ON;
SET FEED OFF; 
SET TERMOUT ON;
</pre>
Allow blank lines in DML
<code>SET SQLBLANKLINES ON </code>

==Transaction==
AUTOCOMMIT => COMMIT at each statement (set to OFF)
COMMITONEXIT => COMMIT when exiting (set to OFF)

==Procedure handling==
Recompile: 
* all: ALTER PACKAGE <PACKAGE_NAME> COMPILE (DEBUG);
* specification: ALTER PACKAGE <PACKAGE_NAME> COMPILE (DEBUG) SPECIFICATION ;
* body: ALTER PACKAGE <PACKAGE_NAME> COMPILE (DEBUG) BODY;

Execute:
* procedure (one-liner): <code> EXECUTE (<PACKAGE_NAME>.)<PROCEDURE_NAME>(<PARAMETERS); </code>

From command line 
* Unix: <code> echo <COMMAND> | sqlplus <CONNECT_STRING> </code>

== Misc ==
A handful:
* clear screen <code> cl scr </code>
* display executed queries: <code> SET ECHO </code>  + launch sqlplus with -s option <code> sqlplus </code>
* get OS command prompt: <code>host / exit </code>
