## Description

This command computes a so called job severity metric. This is an integer which gives a quantitative estimate if a job runs efficiently or not and is used to sort jobs in lists according to their attention demand. It is recommended to execute this command from e.g. a cron job.

## Options

As with any command you get options by executing the following command from the ClusterCockpit root directory:
```
php bin/console help  app:job:severity
```

## Usage

To compute and store the job severity for all jobs in the live job list.
```
php bin/console app:job:severity -r
```

To compute and store job averages for finished jobs in the current running month.
```
php bin/console app:job: severity
```

To compute and store job averages for finished jobs in a specific month execute (YYYY-MM):
```
php bin/console app:job: severity 2018-03
```