## Description

This command computes job averages for the all metrics in the stat metric list. These averages are used to sort jobs in the job list views. Averages get inintilized to zero initially. It is recommended to execute this command from e.g. a cron job. Averages will be recomputed on every call to the command.

## Background

To compute statistical job aggregates offline is a performance optimization. Especially in job lists the SQL queries for aggregates are expensive. The following metrics are presisted in the job table:
* `memUsedAvg`: Average memory capacity used
* `memBwAvg`: Average memory bandwidth
* `flopsAnyAvg`: Average flop rate. For flops any double precision flops are scaled to single precision values (2x).
* `trafficTotalIbAvg`: Average total network traffic
* `trafficTotalLustreAvg`: Average total parallel filesystem traffic

To store those metrics in the jobs make the query for sorting jobs simple and perform well.

## Options

As with any command you get options by executing the following command from the ClusterCockpit root directory:
```
php bin/console help  app:job:avg
```


## Usage

To compute and store the job averages for all jobs in the live job list.
```
php bin/console app:job:avg -r
```

To compute and store job averages for finished jobs in the current running month.
```
php bin/console app:job:avg
```

To compute and store job averages for finished jobs in a specific month execute (YYYY-MM):
```
php bin/console app:job:avg 2018-03
```