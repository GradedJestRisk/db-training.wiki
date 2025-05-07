# Configuration

## General
Entries:
- configuration file `postgresql.conf` [defaults here](https://github.com/postgres/postgres/blob/master/src/backend/utils/misc/postgresql.conf.sample)
- environment variables, eg. `PGDATA`
- parameters, eg `postgres -c shared_buffers=256m`
- in client
  - for server (cluster): `ALTER SYSTEM`
  - for database : `ALTER DATABASE`
  - for user : `ALTER ROLE`

## Log queries

To log all queries, irrespective of their type (DDL, DML) or duration, for all instance of the database, without restarting them.
```postgresql
ALTER SYSTEM SET log_statement = 'all';
ALTER SYSTEM SET log_min_error_statement = info;
ALTER SYSTEM SET log_min_duration_statement=0;
SELECT pg_reload_conf();
```
