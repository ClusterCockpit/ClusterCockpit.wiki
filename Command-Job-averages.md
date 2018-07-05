## Description

This command computes job averages for the all metrics in the stat metric list. These averages are used to sort jobs in the job list views. Averages get inintilized to zero initially. It is recommended to execute this command from e.g. a cron job. Averages will be recomputed on every call to the command.

## Options

As with any command you get its options by executing the following command from ClusterCockpit root directory:
```
php bin/console help  app:job:avg
```


## Usage

To compute and store the job averages for all jobs in the live job list.
```
php bin/console app:job:avg -r
```

To compute and store job averages for finished jobs in the currently running month.
```
php bin/console app:job:avg
```

To compute and store job averages for finished jobs in a specific running month execute (YYYY-MM):
```
php bin/console app:job:avg 2018-03
```