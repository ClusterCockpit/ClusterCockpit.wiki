Symfony uses the Doctrine ORM for mapping PHP classes on SQL database tables.
Database access for Doctrine is configured using the environment variable `DATABASE_URL`.
MySQL as well as MariaDB are supported, cc-docker currently uses MySQL 8.0.

--------------------------------------------------------------------------------
**Notice:** You have to set the `server_version` option in `./config/packages/doctrine.yaml` to your specific SQL server. Default is 
```
        server_version: '8.0'
```
for MySQL 8.0. The version must be specified as a quoted string. If you are running a MariaDB database, you must prefix the `server_version` value with mariadb- (e.g. server_version: `mariadb-10.4.14`).

--------------------------------------------------------------------------------

The syntax for `DATABASE_URL` is:
```
DATABASE_URL=mysql://<username>:<password>@<server ip>:3306/<database name>
```

The database has to be created and initialized before it can be used by ClusterCockpit.

## Database setup if using cc-docker

All necessary information is set in the docker compose `.env` file that is located at the root of the cc-docker repository.
The database and the database user is created by the MySQL docker container.
The MySQL container will load any SQL dump that is located in `./data/sql-init`.
The standard SQL init dumps used by cc-docker are located in `./data/sql-source`. You may copy your own SQL initialisation dump to `./data/sql-init`. 
The `DATABASE_URL` environment variable is assembled and set in `./php-fpm/Dockerfile`.

## Database setup without cc-docker

You have two options: Either setup and initialize the database from outside ClusterCockpit or by using Symfony commands.
The latter is recommended if you are not familiar with SQL commands.

### Setup by hand

Create database user and ClusterCockpit database either using e.g. PHPMyAdmin (is part of the cc-docker dev environement) or using the MySQL console (here for MySQL 5.7, replace `<username>` with a real username):
```
$ mysql -u root  -p
$mysql> CREATE USER '<username>'@'localhost' IDENTIFIED BY 'mypass';
$mysql> CREATE DATABASE ClusterCockpit CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
$mysql> GRANT ALL PRIVILEGES ON ClusterCockpit.* TO '<username>'@'localhost';
$mysql> quit
```

Import a database dump that contains all required tables:
```
$ mysql -u<username> -p<password> < ClusterCockpit.sql
```

You can download a SQL dump that contains the bare minimum [here](sql/ClusterCockpit.sql).
There is one admin user preconfigured in this dump with credentials:
```
username: admin
password: AdminDev
```

### Setup using Symfony commands

Do not forget to configure the `server_version` option as described above.
The user specified in `DATABASE_URL` has to be allowed to create databases.

Then create the database with:
```
$ php bin/console doctrine:database:create
```

Create migration:
```
$ php bin/console make:migration
```

Execute migration to create tables:
```
$ php bin/console doctrine:migrations:migrate
```

Load fixture data:
```
$ php bin/console doctrine:fixtures:load
```

There is one admin user preconfigured in this dump with credentials:
```
username: admin
password: AdminDev
```
