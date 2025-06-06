# Move data

## Introduction

[Benchmark](https://www.cybertec-postgresql.com/en/bulk-load-performance-in-postgresql/)

Follow COPY progress : `pg_stat_progress_copy` [Doc](https://www.postgresql.org/docs/current/progress-reporting.html#COPY-PROGRESS-REPORTING)

[UNLOGGED or TEMP](https://stackoverflow.com/questions/64696317/temporary-tables-vs-unlogged-tables-performance-in-postgresql)

## Vocabulary

`une version CSV c'est bien pour les perfs`

Pour être sûr bien comprendre, je reformule. Ce n\'est pas le format CSV
qui est rapide, ni l\'utilisation de fichier (parce que écrire sur le FS
et lire c\'est long), ni le fait de faire du batch (parce que le fichier
CSV c\'est du batch aussi). C\'est le fait de mettre à
jour/supprimer/insérer des données en une (1) fois qui va plus vite que
le faire en plusieurs fois. On peut aussi appeller ça du batch, car le
batch est opposé à unitaire, mais le batch désigne aussi des traitements
automatisés récurrents (type scheduling) - et dans notre cas on parle de
batch pour mettre à jour/supprimer/insérer des données en plusieurs
fois. Est-ce juste ? Et donc on parle de CSV, mais on pourrait aussi le
faire via des tables de travail, si le but est de fixer les données à
traiter (ce n\'est pas pour dire de le faire, c\'est pour simplifier
l\'énoncé du besoin).

## Move more than a table

### Old-school : backup PG files

Here, data does NOT limit to table data, but also indexes, roles, code
and include all cluster\'s database

Steps:

-   in pg\_cli, get directory `SHOW data_directory;`
-   stop pg `sudo systemctl stop postgresql`
-   check it\'s stopped `sudo systemctl status postgresql`, should give
    `(..) Stopped PostgreSQL RDBMS.`
-   backup the directory
-   start pg `sudo systemctl start postgresql`
-   check it\'s started `sudo systemctl status postgresql`, should give
    `(..) Started PostgreSQL RDBMS.`

### One schema

Key points:

-   on a single database
-   exports : all instance data (table data + DDL (table structure -
    index definition) )
-   does NOT exports: database container, user, role, index data
-   produce SQL queries, so fully compatible between
    version/architectures..

Steps:
-   export
    `pg_dump -h HOST_NAME -p PORT_NUMBER -U USER_NAME DATABASE_NAME > BACKUP_FILE_NAME`
-   remove database
-   create database
-   import
    `psql -h HOST_NAME -p PORT_NUMBER DATABASE_NAME < BACKUP_FILE_NAME`
-   collect statistics

### One cluster 

On each and every database of the cluster
Exports everything

Steps:

-   export
    `pg_dumpall -h HOST_NAME -p PORT_NUMBER -U USER_NAME > BACKUP_FILE_NAME`
-   remove cluster
-   import `psql -f BACKUP_FILE_NAME postgres`

### import


`pg_restore`

Dump content is encrypted, so to search

-   objects name only : `pg_restore -l ``<FILE-NAME>`{=html}
-   search instruction :
    `pg_restore ``<FILE-NAME>`{=html}`-f - | grep ``<INSTRUCTION>`{=html}
-   extract all :
    `pg_restore ``<ENCRYPTED_DUMP_FILENAME>`{=html}`.pgsql -f - > ``<HUMAN_READBALE_DUMP_FILENAME>`{=html}`.sql`

Import specified:
`pg_restore ``<DUMP-FILE-NAME>`{=html}` --use-list ``<OBJECT-LIST-FILE-NAME>`{=html}

## Move a table

To copy all data from a table to another :
- INSERT 
- CREATE TABLE AS SELECT (CTAS)
- COPY
- pg_bulkload

[Benchmark](https://ongres.com/blog/fastest_way_copy_data_between_postgres_tables)

## Move data chunks 

[Overview](https://til.codes/using-postgres-copy-command-to-copy-data-from-one-server-to-another/)

Do you have shell access to remote server ?
  - yes :  use `COPY`
  - no :
       -  have `psql` access : [\COPY](#slash-copy)
       -  no `psql` access, only `jdbc`:
    
Import to add if data is in a database or a file. 

## Tools

### pg_dump / pg_restore

`pg_dump` is a client program, that can connect to any server version.
It has descending compatibility: a dump created using `pg_dump` v1 can be imported using any `pg_restore` starting from v1.

To understand which parameter are compatible, check [doc](https://www.postgresql.org/docs/current/app-pgdump.html) then [source](https://github.com/postgres/postgres/blob/6e289f2d5da02b450f00fb57f0facc60bd73c0d1/src/bin/pg_dump/pg_restore.c)

#### Formats 
> Dumps can be output in script or archive file formats. 


Script dumps are plain-text files containing the SQL commands required to reconstruct the database to the state it was in at the time it was saved. To restore from such a script, feed it to psql. Script files can be used to reconstruct the database even on other machines and other architectures; with some modifications, even on other SQL database products.

So, to prevent compatibility issues, use plain format (script)

```
pg_dump --format=plain $FILE
psql --file=$FILE
```

The alternative archive file formats must be used with [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) to rebuild the database. They allow pg_restore to be selective about what is restored, or even to reorder the items prior to being restored. The archive file formats are designed to be portable across architectures.

```
pg_dump --format=plain $FILE
pg_restore $FILE
```

Errors you may come against :
- [version mismatch](https://stackoverflow.com/questions/59455783/pg-restore-archiver-unsupported-version-1-14-in-file-header)
- [canceling because of replication](https://stackoverflow.com/questions/14592436/postgresql-error-canceling-statement-due-to-conflict-with-recovery)

#### Dump only data of a single table

This will extract data in plain format, then load on existing table.
It will use $CONNEXION_COUNT count to speed up extract operations.

Extract
```shell
pg_dump \ 
    --host=$HOST --dbname=$DATABASE_NAME --username=$USER_NAME \
    --jobs=$CONNEXION_COUNT \
    --format=plain \
    --encoding="UTF-8" \ 
    --file=$DUMP_FILE_PATH \
    --data-only \
    --table=$TABLE_NAME --verbose
```
Transfer file.

Load data in existing table
```shell
psql \ 
    --host=$HOST --dbname=$DATABASE_NAME --username=$USER_NAME \
    --file=$DUMP_FILE_PATH
``` 

#### Dump structure and data of a single database

This will extract data in compressed files in a single folder, then recreate it on another database. 
It will use $CONNEXION_COUNT count to speed up extract operations.

Extract 
```shell
pg_dump \ 
    --host=$HOST --dbname=$DATABASE_NAME --username=$USER_NAME \
    --jobs=$CONNEXION_COUNT \
    --format=directory \
    --encoding="UTF-8" \ 
    --file=$DUMP_FILE_PATH \
    --data-only \
    --table=$TABLE_NAME --verbose
```  

Transfer directory.

Create database
```shell
pg_restore \
    --host=$HOST --dbname=$DATABASE_NAME --username=$USER_NAME \
    --jobs=$CONNEXION_COUNT \
    $DUMP_FILE_PATH --verbose
``` 


### slash-COPY

[Official documentation](https://www.postgresql.org/docs/current/populate.html) contains great tips about performance.

#### Temporary file

##### No filter
```postgresql
 Connect remotely to source database using psql
\COPY users TO 'users.csv' CSV HEADER

// Connect remotely to target database using psql
\COPY users FROM 'users.csv' WITH CSV HEADER;
```

##### With filter

Use temporary file and a unix stream to filter data to be imported ?

    psql
        -h localhost \
        -d your_primary_db \
        -U postgres -c \
        "\copy users (id, email, first_name, last_name) from STDIN
        with delimiter as ','" \ < /tmp/users.csv


#### Using streams (buffers)

##### No filter

###### Syntax

From a remote database to another remote database
```shell
// SOURCE
psql \
    --username=source_user_name \
    --host=source_host \
    --dbname=source_database_name \
    --command="\\copy users to stdout" | \
// TARGET
psql \
    --username=target_suer_name \
    --host=target_host \
    --dbname=target_database_name \
    --command="\\copy users from stdin"
```



###### Sample

Ie on localhost database, from source to target schema, on `foo` table

Create tables and data
```postgresql
CREATE DATABASE source; 
CONNECT source;
CREATE TABLE foo (ID INTEGER PRIMARY KEY);
INSERT INTO foo VALUES (1);
INSERT INTO foo VALUES (2);

CREATE DATABASE target; 
CONNECT target;
CREATE TABLE foo (ID INTEGER PRIMARY KEY);  
INSERT INTO foo VALUES (0);
INSERT INTO foo VALUES (1);
```

Copy
```shell
psql \
    -U postgres \
    -h localhost \
    -d source \
    -c "\\copy foo to stdout" | \
psql -U postgres \
    -h localhost \
    -d target \
    -c "\\copy foo from stdin"
```


Note: `\COPY` does NOT:

-   create table structure
-   disable constraints (especially PK)
-   ROLLBACK on error

So, in the example below, you get the error message and no row imported
```text
ERROR:  duplicate key value violates unique constraint "foo_pkey"
DETAIL:  Key (id)=(1) already exists.
CONTEXT:  COPY foo, line 1
```

You need to delete the offending record to get it working:
```postgresql
DELETE FROM foo WHERE id=1;
```

Then try again

```text
// launch copy, get 
COPY 2

// Check imported data
CONNECT target
SELECT * FROM foo;
|------|
| id   |
|------|
| 0    |
| 1    |
| 2    |
+------+
```

##### With filter

###### Syntax

```postgresql
\copy (SELECT * FROM foo WHERE id>=3) to stdout
```

###### Sample

Ramp up to avoid this ! Use SQL query as source.

```postgresql
CONNECT source;
CREATE TABLE foo (ID INTEGER PRIMARY KEY);
INSERT INTO foo VALUES (1);
```

```shell
psql \
    -U postgres \
    -h localhost \
    -d source \
    -c "\\copy (SELECT * FROM foo WHERE id>=3) to stdout" | \
psql -U postgres \
    -h localhost \
    -d target \
    -c "\\copy foo from stdin"
COPY 1
```

Check imported data
```postgresql
\CONNECT target
SELECT * FROM foo;
+------+
| id   |
|------|
| 0    |
| 1    |
| 2    |
| 3    |
+------+
```


### pg_bulkload extension

<https://github.com/ossc-db/pg_bulkload>




