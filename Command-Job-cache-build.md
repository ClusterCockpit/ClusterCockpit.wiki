## Description

To lower the response time ClusterCockpit uses a job profile cache. 

## Background

ClusterCockpit uses the PHP PSR-6 caching standard to store precomputed profiling and statistic data for jobs.
The [caching component](https://symfony.com/doc/current/components/cache.html) is already built into Symfony.
There are many different backends for the Symfony cache component, at the moment ClusterCockpit uses the Filesystem backend.

The work for preparing the profiling data for a job scales with:
 * the number of nodes
 * the duration of the job
 * the number of metrics used
 * the time frequency of the metric data

A threshold is used that quantifies the total of the product of above quantities. Only jobs above this threshold will be cached.

## Options

As with any command you get options by executing the following command from the ClusterCockpit root directory:
```
php bin/console help  app:jobcache:build
```

The specific options are:

```
Description:
  Warmup job cache

Usage:
  app:jobcache:build [options] [--] [<day>]

Arguments:
  day                        Apply for day. Day is e.g. 2018-05-30.

Options:
  -N, --numpoints=NUMPOINTS  Cache is build for jobs with more points than numpoints. [default: "0"]
```

## Usage

To create the job cache for jobs on a specific day call. If day is not given the current day is used.
```
php bin/console app:jobcache:build  <day>
```

<day> is in US american date format <year>-<month>-<day>, with month and day with trailing zeros.
Default the configuration key <data_cache_numpoints> specifies above which job size the cache is build and stored. This value can be overwritten with the command line option -N.

## Related commands

