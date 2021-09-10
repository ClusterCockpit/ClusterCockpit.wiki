ClusterCockpit allow users to authenticate against a LDAP server.
Every user must have a local entry in the ClusterCockpit user table, but the authentication is performed via ldap bind.
The logic will check if a password is set for the user that wants to login. If a password is not set authentication will be performed against the configured LDAP server.
Any user that is authenticated via a LDAP server will automatically only get the User Role and therefore can only see its own jobs.

The LDAP configuration has two aspects:
* Configure authentication of users via LDAP bind
* Configure the sync of users against a LDAP user directory

The URL to the LDAP server is configured via the environment variable `LDAP_URL`. Possible protocols are `ldap://` or `ldaps://`.
The raw ldap connection manager is configured in `./config/services.yaml` if you need to change setting or ports:
```
    app.ldap_adapter:
        class: 'Symfony\Component\Ldap\Adapter\ExtLdap\Adapter'
        arguments:
          - connection_string: '%env(LDAP_URL)%'
            # encryption: tls
            options:
              protocol_version: 3
              referrals: false
```

## Configure user authentication

For user authentication besides `LDAP_URL` you need to configure the option `User bind DN string` accessible in the web interface if logged in a admin in Settings/Ldap/User.

This option is set in the docker demo:
```
uid={username},ou=hpc,dc=rrze,dc=uni-erlangen,dc=de
```
Adapt to your needs.

## Configure user sync

The following setting are required to sync the ClusterCockpit user database against a external LDAP server via the Cron command:

* Environment variable `LDAP_PW`: Password for the Ldap user with general search access
* In Settings/Ldap/Search Option `Search DN`: DN for the ldap user with search rights 
* In Settings/Ldap/User Option `Base DN users`: Base DN of user directory (Default in cc-docker: `ou=hpc,dc=rrze,dc=uni-erlangen,dc=de`)
* In Settings/Ldap/User Option `User query filter`: Filter for uid search query (Default in cc-docker: `(&(objectclass=posixAccount)(uid=*))`)
