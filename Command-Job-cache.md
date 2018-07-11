## Description



## Background



## Options

As with any command you get options by executing the following command from the ClusterCockpit root directory:
```
php bin/console help  app:job:cache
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