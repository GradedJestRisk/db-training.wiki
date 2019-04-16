= On docker =
[https://hub.docker.com/r/rafaelri/docker-oracle-xe-11g Original docker image]

Overview
== Install ==
<code> docker pull rafaelri/docker-oracle-xe-11g </code>

== run ==
Run exposing ports 8080 and 1521 and with /var/lib/oracle volume for storing data:
<code> docker run -d -v /home/myuser/oracle:/var/lib/oracle -p 8081:8080 -p 49161:1521 rafaelri/oracle-xe-11g </code>
or
<code> docker run -d -v /home/myuser/oracle:/var/lib/oracle -p 8081:8080 -p 49161:1521 14fd3d0c8cfb </code>

Check with <code> docker logs <CONTAINER_ID> >/code>, you''l get
<pre>
Starting Oracle
Starting Oracle Net Listener.
Starting Oracle Database 11g Express Edition instance.

Trace level is currently 0

Started with pid=25
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(KEY=EXTPROC_FOR_XE)))
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=9dcc12f6d975)(PORT=1521)))

</pre>

== connect ==
=== in container ===
overview:
*<code> docker exec -it <CONTAINER_ID> bash </code>
*<code> /u01/app/oracle/product/11.2.0/xe/bin/sqlplus system/manager@xe </code>

== outside container ===
Overview:
*hostname: localhost
*port: 49161
*sid: xe
*username: system
*password: $ORACLE_PASSWORD

Environment variable for replacing system password (defaults to manager):

ORACLE_PASSWORD

Volumes for storing persistent data

/var/lib/oracle