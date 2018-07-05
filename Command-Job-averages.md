## Description

## Options

As with any command you get its options by executing the following command from ClusterCockpit root directory:
```
php bin/console help  app:job:avg
```


## Usage

To compute and store the job averages for all jobs in the live job list execute:
```
php bin/console app:job:avg -r
```

To compute and store job averages for finished jobs in the currently running month execute:
```
php bin/console app:job:avg
```

To compute and store job averages for finished jobs in a specific running month execute (YYYY-MM):
```
php bin/console app:job:avg 2018-03
```