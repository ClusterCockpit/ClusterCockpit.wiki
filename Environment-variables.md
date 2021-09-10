In ClusterCockpit most external server URLs and Passwords are configured via environment variables.
These can be set either on container level if using a docker setup or from within the web server configuration.

Standard Symfony environment:
```
APP_ENV=prod #either prod or dev
APP_SECRET=67d829bf61dc5f87a73fd814e2c9f629
APP_DEBUG=1 #give meaningful error feedback instead of plain http code
```

External server setup, adopt to your needs:
```
REDIS_URL=redis://cc-redis
LDAP_URL=ldap://cc-ldap
INFLUXDB_URL=http://cc-influxdb:${INFLUXDB_PORT}
INFLUXDB_TOKEN=${INFLUXDB_ADMIN_TOKEN}. #for InfluxDB V2 client
LDAP_PW=${LDAP_PASSWORD}
DATABASE_URL=mysql://${MYSQL_USER}:${MYSQL_PASSWORD}@cc-db:3306/${MYSQL_DATABASE}
```