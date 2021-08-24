Symfony uses the Doctrine ORM for mapping PHP classes on SQL database tables.
Database access for Doctrine is configured using the environment variable `DATABASE_URL`.
MySQL as well as MariaDB are supported, cc-docker currently uses MySQL 8.0.

The syntax for `DATABASE_URL` is:
```
DATABASE_URL=mysql://<username>:<password>@<server ip>:3306/<database name>
```

The database has to be created and initialized before it can be used by ClusterCockpit.

## Database setup if using cc-docker

All necessary information is set in the docker compose `.env` file that is located at the root of the cc-docker repository.
The database and the database user is created by the MySQL docker container.
The MySQL container will load any SQL dump that is located in `./data/sql-init`. The standard SQL init dumps used by cc-docker are located in `./data/sql-source`. You may copy your own SQL initialisation dump to `./data/sql-init'. 
The `DATABASE_URL` environment variable is assembled and set in `./php-fpm/Dockerfile`.

## Database setup without cc-docker

