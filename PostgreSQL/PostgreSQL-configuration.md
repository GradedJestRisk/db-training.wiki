# Configuration

Entries:
- configuration file `postgresql.conf`
- environment variables, eg. `PGDATA`
- parameters, eg `postgres -c shared_buffers=256m`
- in client
  - for server (cluster): `ALTER SYSTEM`
  - for database : `ALTER DATABASE`
  - for user : `ALTER ROLE`
