The web application offers multiple command line scripts for management tasks. Commands are classified in namespaces. Symfony and also other components (as e.g. the doctrine ORM) make extensive use of console commands. The commands specific for ClusterCockpit are grouped the `app` namespace.

You can get a list of all console commands by executing (from the root of your Symfony project):

```
php bin/console list
```

To get help about usage of a specific command use (here for the app:user command):

```
php bin/console help  app:user
```

## ClusterCockpit commands

Currently the following command are available:

* `app:job:severity`                     Rebuild job severity metric
* `app:job:stat`                          Compute and store job averages
* `app:job:cache`                         Build job cache for running jobs
* `app:cache:builddate`                     Build job cache for finished jobs
* `app:cache:drop`                          Drop job cache
* `app:job:export`                          Export a job
* `app:user`                                Add and manage User accounts
