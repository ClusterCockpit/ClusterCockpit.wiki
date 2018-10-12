## Description

To lower the response time ClusterCockpit uses a job profile cache. 

## Background

ClusterCockpit uses the PHP PSR-6 caching standard to store precomputed profiling and statistic data for jobs.
The [caching component](https://symfony.com/doc/current/components/cache.html) is already built into Symfony.


## Options

As with any command you get options by executing the following command from the ClusterCockpit root directory:
```
php bin/console help  app:jobcache:build
```

## Usage

To compute and store the job averages for all jobs in the live job list.
```
php bin/console app:jobcache:build  
```

To compute and store job averages for finished jobs in the current running month.
```
php bin/console app:job:avg
```

To compute and store job averages for finished jobs in a specific month execute (YYYY-MM):
```
php bin/console app:job:avg 2018-03
```

## Related commands