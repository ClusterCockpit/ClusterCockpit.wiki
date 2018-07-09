## Description

This command exports a job to disk. The files will be written to:
```
<ClusterCockpit root>/var/export/<jobID>/
```

Job meta data is stored in `meta.yml`. For every metric (Metric list `view`) one data file is written with the first column being the timeduration since job start and the following columns being the node data.
This file can be directly used as input for a plot application as e.g. xmgrace.

## Options

As with any command you get options by executing the following command from the ClusterCockpit root directory:
```
php bin/console help  app:job:export
```

## Usage

To export a job to disk call:
```
php bin/console app:job:export <jobID>
```
