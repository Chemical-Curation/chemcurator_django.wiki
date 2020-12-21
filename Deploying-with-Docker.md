This page details how to deploy a production-ready instance of this application using Docker.

## Configuration

Read more about how this application is configured [in the wiki](https://github.com/Chemical-Curation/chemcurator_django/wiki/Configuration). It is imperative that the backend is served via TLS (i.e. `https://`) to protect clear-text credentials used for authentication.

## Deployment

A Dockerfile is placed at the root of this repository. An easy way to use this is via docker-compose. The following docker-compose script will launch an efficient and secure stack to use in production.

The stack includes

-   a `chemcurator_django` instance running the API
    -   exposed at port 8000
    -   8 Gunicorn gevent based processes
-   a `chemcurator_django` instance running the admin interface
    -   exposed at port 8001
    -   2 Gunicorn gevent based processes
-   a non-persistent Redis instance
    -   private to the Docker network
    -   used for cache
-   a pgbouncer instance
    -   private to the Docker network
    -   used to pool connections to a PostgreSQL server
    -   Each request/response cycle to Django will open/close a database connection. This overhead is significant and especially problematic in an API where many small requests are expected. A connection pool removes this overhead.

The following variables in the docker-compose script **must** be replaced or set via environment variables in order for the script to work:

-   `${ADMIN_BRANCH}`: the branch (or commit) of chemcurator_django you want to base the admin container on.
-   `${ADMIN_DOMAIN}`: the domain name the chemcurator_django admin instance will be reached at.
-   `${ADMIN_SECRET_KEY}`: a long secret to use for the chemcurator_django admin instance.
-   `${API_BRANCH}`: the branch (or commit) of chemcurator_django you want to base the API container on.
-   `${API_DOMAIN}`: the domain name the chemcurator_django API container will be reached at.
-   `${API_SECRET_KEY}`: a long secret to use for the chemcurator_django API instance.
-   `${SPA_DOMAIN}`: the domain name where a website will make use of the API.
-   `${SQL_DATABASE}`: the PostgreSQL database to use for the application.
-   `${SQL_HOST}`: the hostname where the PostgreSQL instance runs at.
-   `${SQL_PASSWORD}`: the password to login to the PostgreSQL instance.
-   `${SQL_PORT}`: the port of the PostgreSQL instance.
-   `${SQL_USER}`: the username to login to the PostgreSQL instance.

### docker-compose.yaml

```yaml
version: "3.1"

services:
    chemreg-api:
        build:
            context: https://github.com/Chemical-Curation/chemcurator_django.git#${ADMIN_BRANCH}
        image: chemreg-django
        restart: unless-stopped
        environment:
            CACHE_URL: redis://redis:6379/0
            DATABASE_URL: postgres://pgbouncer:5432/${SQL_DATABASE}
            DEBUG: "false"
            SECRET_KEY: ${API_SECRET_KEY}
            SESSION_COOKIE_AGE: 900
            URL_CONF: api
            WEB_CONCURRENCY: 8
            WHITELIST_CORS: ${SPA_DOMAIN}
            WHITELIST_HOST: ${API_DOMAIN}
            WHITELIST_LOCAL: "false"
            RESOLUTION_URL: https://point.to.resolver.url
        ports:
            - 8000:8000
    chemreg-admin:
        build:
            context: https://github.com/Chemical-Curation/chemcurator_django.git#${API_BRANCH}
        image: chemreg-django
        restart: unless-stopped
        environment:
            CACHE_URL: redis://redis:6379/1
            DATABASE_URL: postgres://pgbouncer:5432/${SQL_DATABASE}
            DEBUG: "false"
            SECRET_KEY: ${ADMIN_SECRET_KEY}
            SESSION_COOKIE_AGE: 900
            URL_CONF: admin
            WEB_CONCURRENCY: 2
            WHITELIST_HOST: ${ADMIN_DOMAIN}
            WHITELIST_LOCAL: "false"
            RESOLUTION_URL: https://point.to.resolver.url
        ports:
            - 8001:8000
    redis:
        image: redis:5-alpine
        restart: unless-stopped
    pgbouncer:
        image: pgbouncer/pgbouncer:1.12.0
        restart: unless-stopped
        environment:
            DATABASES_HOST: ${SQL_HOST}
            DATABASES_PASSWORD: ${SQL_PASSWORD}
            DATABASES_PORT: ${SQL_PORT}
            DATABASES_USER: ${SQL_USER}
            PGBOUNCER_LISTEN_PORT: 5432
```
