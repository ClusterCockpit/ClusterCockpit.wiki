Symfony uses the Doctrine ORM for mapping PHP classes on SQL database tables.
Database access for Doctrine is configured using the environment variable `DATABASE_URL`.
MySQL as well as MariaDB are supported, cc-docker currently uses MySQL 8.0.

The syntax for `DATABASE_URL` is:
```
DATABASE_URL=mysql://<username>:<password>@<server ip>:3306/<database name>
```

The database has to be created and initialized before it can be used by ClusterCockpit.

## Database setup if using cc-docker

