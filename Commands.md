The web application offers multiple command line scripts for management tasks. Commands are classified in namespaces. Symfony and also other components (as e.g. the doctrine ORM) make extensive use of console commands. The commands specific for ClusterCockpit are grouped in the `app` namespace.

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

* `app:job:severity`                     [[Rebuild job severity|Command Job severity]]
* `app:job:stat`                         [[Compute and store job averages|Command Job averages]] 
* `app:job:cache`                        [[Manage job cache|Command Job cache]]
* `app:job:export`                       [[Export a job to disk|Command Job export]]
* `app:user`                             [[Manage User accounts|Command User accounts]]