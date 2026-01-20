# BigQuery

[Doc](https://docs.cloud.google.com/bigquery/docs/introduction-sql)


## Features

SQL-compliant

OLAP (OnLine Analytical Processing), column-oriented storage

Partition

Cluster

Temporary table

View

Procedural

Concurrency control
[SO](https://stackoverflow.com/questions/60866909/what-is-the-transaction-isolation-level-in-bigquery)

## Structure

Level:
- project
- dataset
- table


## Create table - DDL

[Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language)

Integrity constraints are not enforced:
- primary key
- foreign key

There is no sequence, or auto-incrementing fields. You should rely to external code or use `GENERATE_UUID`

```sql
CREATE TABLE employee(
  id STRING
);

INSERT INTO employee (id)
SELECT GENERATE_UUID()
```

## Create, update, delete data - DML

[Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax)


## Query - DML


Identifier (table name) are escaped with backticks.
```
SELECT *
FROM `dataset.products`
```

## Access - DCL 

[Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-control-language)


## Transaction : TCL

Not available in console queries, only in sessions and scripts.

```sql
BEGIN TRANSACTION 

DELETE FROM employee;

# ROLLBACK TRANSACTION

COMMIT TRANSACTION
```

## Editor

Shortcut:
- execute : Ctrl + Enter
- complete: Ctrl + Space
- format: Ctrl + Shift + F
- comment : Ctrl + /