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

Here is an example how to run this from a cron job in a production environment:

```
# Edit this file to introduce tasks to be run by cron.
APP_ENV=prod
APP_SECRET=<YOUR SECRET>
DATABASE_URL=mysql://symfony:<SQL PASSWORD>@127.0.0.1:3306/ClusterCockpit
LDAP_PW=<LDAP PASSWORD>

# m h  dom mon dow   command
php <FULL PATH>/ClusterCockpit/bin/console app:cron syncUsers >><FULL PATH TO LOG>/log/monitoring-error.log  2>&1
```