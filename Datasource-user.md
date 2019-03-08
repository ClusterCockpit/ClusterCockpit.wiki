ClusterCockpit employs a User table which contains the account infos for ClusterCockpit users as well as user accounts used in the HPC center. ClusterCockpit users are added or changed from the command line or the _Users_ entry in the left sidebar of the Configuration view. Other user accounts have to be synced. You may sync your user account importing the information from a `passwd` file. ClusterCockpit also offers to sync the users from a ldap directory. Both import options are part of the `app:cron` command.

The table schema for the user table is visible in the [User Entity class](../blob/master/src/Entity/User.php).

## Configure email base address

ClusterCockpit requires to set a email address for every user. This may used send automated emails to user but is currently not used yet. On user imports the email address is generated from the userId and a base address configured in settings (Settings->Sidebar:Options:General).  

## Import users from passwd file

To import system users from a passwd file use the following command:
```
php bin/console  app:cron importUsers -f ~/passwd.txt
```

## Import users from ldap

