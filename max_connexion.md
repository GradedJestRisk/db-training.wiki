Le nombre maximal de connexions dépend en pratique des accès concurrents:
sur les CPU, lié au nombre de CPU;
sur l’I/O, lié à la technologie de stockage : SSD ou HDD.


[L’heuristique](https://wiki.postgresql.org/wiki/Number_Of_Database_Connections) la plus utilisée sur PostgreSQL est  connections = 2 * cpu_core_count + spindle_count. Si vous utilisez une valeur plus élevée, le temps de réponse moyen peut augmenter.

Remplacer `spindle_count` par [effective_io_concurrency](https://www.postgresql.org/docs/current/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-IO) ?

https://dba.stackexchange.com/questions/228663/what-is-effective-spindle-count

https://wiki.postgresql.org/wiki/Number_Of_Database_Connections

https://github.com/le0pard/pgtune/blob/92976061ccea9b886482bbb00243c5c495bc8813/src/features/configuration/configurationSlice.js#L107

Values:
- web : 200,
- datawarehouse : 40

Dalibo DBA2

> La valeur 100 pour max_connections est généralement suffisante. Il peut être intéressant de la dimi‑
nuer pour se permettre de monter work_mem et autoriser plus de mémoire de tri. Il est possible de
monter max_connections pour qu’un plus grand nombre de clients puisse se connecter en même
temps.