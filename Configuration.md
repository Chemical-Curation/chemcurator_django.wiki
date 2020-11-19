All settings are configured via environment variables.

An easy way to use environment variables is to make a ".env" file at the root of your "chemcurator_django" repository. Alternatively, environment variables may be set via your operating system.

# Table of contents

-   [`CACHE_URL`](#cache_url-TOC)
-   [`COMPOUND_PREFIX`](#compound_prefix-TOC)
-   [`DATABASE_URL`](#database_url-TOC)
-   [`DEBUG`](#debug-TOC)
-   [`RESOLUTION_URL`](#resolution_url-TOC)
-   [`SESSION_COOKIE_AGE`](#session_cookie_age-TOC)
-   [`SECRET_KEY`](#secret_key-TOC)
-   [`URL_CONF`](#url_conf-TOC)
-   [`WHITELIST_CORS`](#whitelist_cors-TOC)
-   [`WHITELIST_HOST`](#whitelist_host-TOC)
-   [`WHITELIST_LOCAL`](#whitelist_local-TOC)
-   [`WEB_CONCURRENCY`](#web_concurrency-TOC)

---

## `CACHE_URL` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `locmemcache://`
-   production recommendation: `redis://`

The URL of the cache backend. You **must** use either Redis or Memcached in production.

Examples:

-   Database: `dbcache://`
-   Dummy: `dummycache://`
-   File: `filecache://`
-   Local memory: `locmemcache://`
-   Memcached (C driver): `memcache://`
-   Memcached (Python driver): `pymemcache://`
-   Redis: `redis://`

## `COMPOUND_PREFIX` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `DTX`

The prefix to place in the CID. Defaults to "DTX".

## `DATABASE_URL` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `sqlite:///.sqlite3`
-   production recommendation: `postgres://{user}:{password}@{ip_address}:{port_number}/{database_name}`

The URL of the database backend. Using SQLite is **not recommended** for production.

Examples:

-   Amazon Redshift: `redshift://`
-   Microsoft SQL Server: `mssql://`
-   MySQL and MariaDB: `mysql://`
-   Oracle SQL: `oracle://`
-   PostgreSQL: `postgres://`
-   SQLite: `sqlite://` (in-memory if blank)

## `DEBUG` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `true`
-   production recommendation: `false`

A string representing a boolean to control Django's debugging mode. Read more about this setting in the [Django documentation](https://docs.djangoproject.com/en/3.0/ref/settings/#debug). Debugging turned on is **not** suitable for production.

## `RESOLUTION_URL` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `[empty string]`
-   production recommendation: `http://127.0.0.1:5000` 

The necessary URL for serving the Resolver.

## `SESSION_COOKIE_AGE` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `900`
-   production recommendation: `900`

The number of seconds the session is kept alive when the client is idle. Read more about this setting in the [Django documentation](https://docs.djangoproject.com/en/3.0/ref/settings/#session-cookie-age).

## `SECRET_KEY` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `secret`
-   production recommendation: a very log and random string

A string used for many cryptography functions in Django. Read more about this setting in the [Django documentation](https://docs.djangoproject.com/en/3.0/ref/settings/#secret-key). You **must** change the secret key in production.

## `URL_CONF` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `api`
-   production recommendation: N/A

The URLs to serve. Can be set to `api` for the API application or `admin` for the admin application.

## `WHITELIST_CORS` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `[empty string]`
-   production recommendation: `chemreg.epa.gov` or other domain

The domain name serving a website that uses this API.

## `WHITELIST_HOST` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `[empty string]`
-   production recommendation: `api.chemreg.epa.gov` or other domain

The domain name serving this application.

## `WHITELIST_LOCAL` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `true`
-   production recommendation: `false`

Allow 127.0.0.1, localhost, and 0.0.0.0 to access the API via CORS and directly.

## `WEB_CONCURRENCY` <sup><sup><sup>[TOC](#table-of-contents)</sup></sup></sup>

-   default: `1`
-   production recommendation: `[varies]`

The number of processes the server runs. Each process is capable of running 1,000 [gevent](http://www.gevent.org/) threads.