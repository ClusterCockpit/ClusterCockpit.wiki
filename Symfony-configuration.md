The following Symfony configuration settings have to be reviewed:
* Set the `server_version` option in `./config/packages/doctrine.yaml` to your specific SQL server. Default is
   
   ```
   server_version: '8.0'
   ```
   for MySQL 8.0. The version must be specified as a quoted string. If you are running a MariaDB database, you must prefix the 
   `server_version` value with mariadb- (e.g. server_version: `mariadb-10.4.14`).

* Configure which implementation of MetricDataRepository should be used in `./config/services.yaml`:
   
   ```
    App\Repository\MetricDataRepository: '@App\Repository\InfluxDBv2MetricDataRepository'
   ```
   Options currently are `InfluxDBv2MetricDataRepository` (the default) and `InfluxDBMetricDataRepository`.

* Configure the caching backend in `./config/packages/cache.yaml`:
   
   ```
   app: cache.adapter.redis
   default_redis_provider: '%env(REDIS_URL)%'
   ```
   Options are `cache.adapter.redis` (the default), other possible adapters are documented [here](https://symfony.com/doc/current/components/cache.html#available-cache-adapters).
* **Todo** Describe LDAP options