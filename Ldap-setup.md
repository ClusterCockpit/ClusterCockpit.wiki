ClusterCockpit allow users to authenticate against a LDAP server.
Every user must have a local entry in the ClusterCockpit user table, but the authentication is performed via ldap bind.
The logic will check if a password is set for the user that wants to login. If a password is not set authentication will be performed against the configured LDAP server.
Any user that is authenticated via a LDAP server will automatically only get the User Role and therefore can only see its own jobs.

The LDAP configuration has two aspects:
* Configure authentication of users via LDAP bind
* Configure the sync of users against a LDAP user directory

The raw ldap connection manager is configured in `./config/services.yaml`:
```
    app.ldap_adapter:
        class: 'Symfony\Component\Ldap\Adapter\ExtLdap\Adapter'
        arguments:
          - connection_string: 'ldap://cc-ldap'
            # encryption: tls
            options:
              protocol_version: 3
              referrals: false
```

## Configure user authentication

