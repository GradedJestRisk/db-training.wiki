# Maintenance workers

## AUTOVACUUM

## Background writer

To disable, set  `bgwriter_lru_maxpages` to 0

Statistics
````postgresql
select * from pg_stat_bgwriter;
````

Reset stats
```postgresql
SELECT pg_stat_reset_shared('bgwriter');
```


## Checkpointer

To disable, set `checkpoint_timeout` to 1d