ClusterCockpit uses a User table which contains the account infos for ClusterCockpit users as well as user accounts used in the HPC center. ClusterCockpit users are added or changed from the command line or the _Users_ entry in the left sidebar of the Configuration view. Other user accounts have to be synced. You may sync your user account importing the information from a `passwd` file. ClusterCockpit also offers to sync the users from a ldap directory. Both import options are part of the `app:cron` command. Of course you can also sync users by other means directly to the ClusterCockpit mysql database. Regular user authentication is only supported by ldap bind. 

The table schema for the user table is visible in the [User Entity class](../blob/master/src/Entity/User.php).

## Configure email base address

ClusterCockpit requires to set a email address for every user. This may be used to send automated emails to users but is currently not active yet. On user imports the email address is generated from the userId and a base address configured in settings (Settings->Sidebar:Options:General).  

## Import users from passwd file

To import system users from a passwd file use the following command (remove non HPC accounts from the file before import):
```
php bin/console  app:cron importUsers -f ~/passwd.txt
```

## Import users from ldap

To sync users from a ldap directory you need to configure the required configuration keys for ldap in Settings/Options/Ldap. The password must be set as environment variable `LDAP_PW` (you may use the .env file for that).

To verify that ldap access is setup correctly use the `app:user:ldap` command which dumps the raw ldap query:

```
php bin/console app:user:ldap
```

For regular syncing of users use the `syncUsers` task with the `app:cron` command:

```
php bin/console  app:cron syncUsers
```

Here is a simple example how to run this from a cron job in a production environment:

```
# Edit this file to introduce tasks to be run by cron.
APP_ENV=prod
APP_SECRET=<YOUR SECRET>
DATABASE_URL=mysql://symfony:<SQL PASSWORD>@127.0.0.1:3306/ClusterCockpit
LDAP_PW=<LDAP PASSWORD>

# m h  dom mon dow   command
php <FULL PATH>/ClusterCockpit/bin/console app:cron syncUsers >> <FULL PATH TO LOG>/log/monitoring-error.log  2>&1
```

### Cron Inside Docker Container

When using a dockerized setup for ClusterCockpit (e.g. cc-docker), it is recommended to set up the command as a cron job inside the container which holds the symfony tree for ClusterCockpit.

In this example, the `php:8.0-fpm-alpine` container image is used, which already includes an installed (but inactive) cron daemon and the following folder structure in `/etc/periodic/`. Log into the running container by `docker exec -it php-fpm /bin/bash`, then enter:

```
bash-5.1# ls -la /etc/periodic/
total 44
drwxr-xr-x    1 root     root          4096 Nov 23 10:07 .
drwxr-xr-x    1 root     root          4096 Nov 23 09:58 ..
drwxr-xr-x    2 root     root          4096 Aug 27 11:05 15min
drwxr-xr-x    1 root     root          4096 Nov 23 10:07 daily
drwxr-xr-x    2 root     root          4096 Aug 27 11:05 hourly
drwxr-xr-x    2 root     root          4096 Aug 27 11:05 monthly
drwxr-xr-x    2 root     root          4096 Aug 27 11:05 weekly

```

The crontable is as well already precofigured as (edit via `crontab -e`):

```
# do daily/weekly/monthly maintenance
# min   hour    day     month   weekday command
*/15    *       *       *       *       run-parts /etc/periodic/15min
0       *       *       *       *       run-parts /etc/periodic/hourly
0       2       *       *       *       run-parts /etc/periodic/daily
0       3       *       *       6       run-parts /etc/periodic/weekly
0       5       1       *       *       run-parts /etc/periodic/monthly
```

At this point you can either edit/add a crontab line calling the `app:cron` command directly (see above), or setup a "Runner"-Script, which has to be located inside the desired interval-folder (Recommended: `/etc/periodic/daily`), like this:

```
#!/bin/bash
#Optional# echo "Start LDAP User Sync ..." >> /var/www/symfony/var/log/monitoring.log
#Optional# date >> /var/www/symfony/var/log/monitoring.log
php /var/www/symfony/bin/console app:cron syncUsers >> /var/www/symfony/var/log/monitoring.log  2>&1
```

Cron will execute `run-parts <Interval Folder>`, which in turn will execute all scripts inside the given folder. The script name has to follow a specific set of conventions, in short: No special characters, even for the file ending. Thus, our recommended name is `/etc/periodic/daily/runLdapSync`. For more detail, see https://manpages.ubuntu.com/manpages/bionic/en/man8/run-parts.8.html .

Finally, you have to start the daemon itself, calling `bash-5.1# crond` while logged into the container. Do not forget to make the runner-script executable before.

### Automatic Cron Setup

[TBC]