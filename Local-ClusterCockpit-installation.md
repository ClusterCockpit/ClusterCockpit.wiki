## Dependencies

To install and use ClusterCockpit the following dependencies have to be fulfilled:
- PHP 8.0 or newer
- MySQL or MariaDB
- [Composer](https://getcomposer.org) - PHP package manager
- [Yarn](https://yarnpkg.com/) - Node package manager
- [Symfony CLI](https://symfony.com/download) - Symfony command line tool
- Optional: Apache or Nginx web server
- Optional: [InfluxDB](https://docs.influxdata.com/influxdb/v1.7/introduction/getting-started/) time series database

We recommend to use this [Docker compose setup](https://github.com/ClusterCockpit/cc-docker) for having a look on ClusterCockpit or development.
This docker setup already includes the option to download fake monitoring data.

## Configure PHP

The default PHP memory limit is too low for most Symfony applications. You may
also need to enable some PHP extensions. Please note that these settings are
required to run Symfony at all. Please consult the Symfony documentation for
performance optimized PHP settings in production mode.

Please check and if required set or uncomment the following setting in
`php.ini` (Ususally located in `/etc/php/php.ini`):

```
memory_limit = 1G
```

Symfony requires the following PHP extension which are usually included in the
standard PHP installation: `curl, iconv, ldap, mysqli, pdo_mysql`. Please refer
to a Google search how to install PHP extensions on your OS if an extension is missing.

## Install ClusterCockpit

Symfony applications are operated in so called environments.  The `dev`
environment is for development and testing and is usually used together with
the builtin PHP web server listening on a local port. For production the
environment should be switched from `dev` to `prod`. This enables
performance optimisations and is usually used together with a web server, as
e.g. Apache. Below instructions apply to a development setup and are intended
to be used by someone developing or testing ClusterCockpit. Please refer to the
Wiki if you want to install ClusterCockpit in a production environment.

## Preparation

1. Clone repository

You may use
```
$ git clone git@github.com:ClusterCockpit/ClusterCockpit.git ClusterCockpit
```
if you have a github account or you can use https:

```
$ git clone https://github.com/ClusterCockpit/ClusterCockpit.git ClusterCockpit
```

2. Install required PHP version

You need at least PHP 8.0 or higher. Please refer to
Google for how to install PHP on your operating system.

3. Setup database backends

At the moment all development was done using  MySQL. MariaDB or
PostgresSQL where not tested but should also work.

Create symfony database user and ClusterCockpit database:

```
$ mysql -u root  -p
$mysql> CREATE USER 'username'@'localhost' IDENTIFIED BY 'mypass';
$mysql> CREATE DATABASE ClusterCockpit CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
$mysql> GRANT ALL PRIVILEGES ON ClusterCockpit.* TO 'username'@'localhost';
$mysql> quit
```

We recommend InfluxDB as database backend for the metric data. The following
are optimizes settings in `influxdb.yml` to start with. Still due to the
complexity of this topic for optimized settings for mySQL as well as influxDB
refer to documentation on the web.

```
[data]
   index-version = "tsi1"
   wal-fsync-delay = "100ms"
   cache-max-memory-size = "2g"
   cache-snapshot-memory-size = "1g"

[http]
   auth-enabled = true
   reporting-disabled = true
   log-enabled = false

[data]
   query-log-enabled = false

[continuous_queries]
   log-enabled = false
   run-interval = "1m"
```

The following steps need to be executed to setup InfluxDB. Enter influx shell:

```
influx   -precision=s
```

Create admin user for influxDB and ClusterCockpit metric database:

```
> CREATE USER admin WITH PASSWORD 'pass' WITH ALL PRIVILEGES
> CREATE DATABASE ClusterCockpit WITH DURATION 540d NAME data
```

On subsequent influx shell sessions you have to authenticate, for example by
entering the auth command in the influx shell. To create more users enter for
example:

```
> auth
username: admin
password:
> CREATE USER "symfony" WITH PASSWORD 'password'
> GRANT READ ON "ClusterCockpit" TO "symfony"
> CREATE USER "telegraf" WITH PASSWORD 'password'
> GRANT WRITE ON "ClusterCockpit" TO "telegraf"

```