## From v1.x to v2.0

* Create SQL database dump using phpmyadmin. Name this dump `ClusterCockpit-old.sql`
* Drop ClusterCockpit database for example using `DROP DATABASE ClusterCockpit;` in a SQL console
* After switching to v2 Version create new ClusterCockpit DB using commands described [here](https://github.com/ClusterCockpit/ClusterCockpit/wiki/Database-initialisation#setup-using-symfony-commands)
* Create a SQL database dump of the new version using phpmyadmin. Name this dump `ClusterCockpit-new.sql`
* Run skript `migrate-v1tov2.pl` in the same directory as the SQL dump files
