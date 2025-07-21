# Docker images

[Not in production](https://pigsty.io/blog/db/pg-in-docker/)

Several flavors:
- [official (including alpine)](https://github.com/docker-library/docs/blob/master/postgres/)
- [bitnami](https://github.com/bitnami/containers/tree/main/bitnami/postgresql)

Have a look at [environment variables](https://github.com/docker-library/docs/blob/master/postgres/README.md#environment-variables)

## bitnami

Directories:
- data: `/bitnami/postgresql/data`
- temp: `/bitnami/postgresql/data/base/pgsql_tmp`
- configuration : `/opt/bitnami/postgresql/conf`

```postgresql
SELECT name, setting 
FROM pg_settings WHERE name IN ('config_file','data_directory');
```

```shell
find . -name "*.conf"
```


### Access fs

```yaml
    volumes:
      - ./data:/bitnami/postgresql
```

```shell
mkdir data
chmod o+rw data
# Start container

# CLI
sudo su
ls -ltr data

# GUI
nautilus admin://$PATH_TO_VOLUME
```


