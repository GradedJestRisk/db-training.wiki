# Configuration

## General


Different levels :
- configuration file `postgresql.conf` [defaults here](https://github.com/postgres/postgres/blob/master/src/backend/utils/misc/postgresql.conf.sample);
- environment variables in container, eg. `PGDATA`;
- parameters in container entrypoint, eg `postgres -c shared_buffers=256m`;
- set up in client:
  - for server (cluster): `ALTER SYSTEM`
  - for database : `ALTER DATABASE`
  - for user : `ALTER ROLE`
  - for session : `ALTER SESSION`

## Log queries

[What to log - `log_statement`](https://www.postgresql.org/docs/current/runtime-config-logging.html#GUC-LOG-STATEMENT):
- `none`
- `ddl` : DDL (`CREATE TABLE`)
- `mod` : DDL (`CREATE TABLE`) + DQL (`SELECT`) + DML (`INSERT`) + DCL (`GRANT`)
- `all` : DDL (`CREATE TABLE`) + DQL (`SELECT`) + DML (`INSERT`) + DCL (`GRANT`) + ?

[When to log - `log_min_duration_statement` ](https://www.postgresql.org/docs/current/runtime-config-logging.html#GUC-LOG-MIN-DURATION-STATEMENT):
- `-1` : log nothing
- `30s`: log queries which last at least 30 seconds, upon completion
- `0` : log all queries, upon completion 


To log all queries, irrespective of their type (DDL, DML) or duration, for all instances of the database, without restarting them.
```postgresql
ALTER SYSTEM SET log_statement = 'all';
ALTER SYSTEM SET log_min_duration_statement=0;
SELECT pg_reload_conf();
```

To log all DDL/DML/DQL lasting more than 10 seconds, for all instance of the database, without restarting them.
```postgresql
ALTER SYSTEM SET log_statement = 'mod';
ALTER SYSTEM SET log_min_duration_statement='10s';
SELECT pg_reload_conf();
```

To test
``` 
# start you postgresql container
docker logs --follow $CONTAINER_NAME
psql --dbname "host=localhost port=5400 dbname=database user=user password=password" --command="SELECT pg_sleep(15);"
``` 

You'll get
``` 
2025-05-07 12:31:49.143 UTC [1633] LOG:  duration: 15014.740 ms  statement: SELECT pg_sleep(15);
```

## Log errors

[`log_min_error_statement`](https://www.postgresql.org/docs/current/runtime-config-logging.html#GUC-LOG-MIN-ERROR-STATEMENT)

By default: `ERROR` level events are considered errors and logged.

You can deactivate (why would you do that ?) error logging by setting to `PANIC`.

If you consider lower-criticity events to be worth logging, lower to this level (criticity ascending):
- DEBUG5
- DEBUG4
- DEBUG3
- DEBUG2
- DEBUG1
- INFO
- NOTICEs
- WARNING
- ERROR
- LOG
- FATAL
- PANIC
