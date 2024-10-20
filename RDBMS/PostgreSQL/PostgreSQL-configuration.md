# Configuration

Entries:
- configuration file `postgresql.conf` [defaults here](https://github.com/postgres/postgres/blob/master/src/backend/utils/misc/postgresql.conf.sample)
- environment variables, eg. `PGDATA`
- parameters, eg `postgres -c shared_buffers=256m`
- in client
  - for server (cluster): `ALTER SYSTEM`
  - for database : `ALTER DATABASE`
  - for user : `ALTER ROLE`
