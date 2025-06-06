# IDE

## Datagrip

## PgAdmin

### Install
From [https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html official doc]

Use a container
<pre>
docker pull dpage/pgadmin4
docker run -p 80:80 \
    -e 'PGADMIN_DEFAULT_EMAIL=user@domain.com' \
    -e 'PGADMIN_DEFAULT_PASSWORD=SuperSecret' \
    -d dpage/pgadmin4
</pre>

### Setup
Create connection. If you've got an error message, after double-checking what you typed, make you enables access from outside in pg. 

##  OmniDB
[https://omnidb.org/en/documentation-en/13-debug-plpgsql-functions-en Write and debug]
