# BigQuery

[Doc](https://docs.cloud.google.com/bigquery/docs/introduction-sql)


## Features

OLAP, column-oriented storage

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

## Create, update, delete data - DML

[Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax)

## Query


Identifier (table name) are escaped with backticks.
```
SELECT *
FROM `dataset.products`
```

SQL-compliant : Google SQL

## Access - DCL 

[Doc](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-control-language)


## Editor

Shortcut:
- execute : Ctrl + Enter
- complete: Ctrl + Space
- format: Ctrl + Shift + F
- comment : Ctrl + /