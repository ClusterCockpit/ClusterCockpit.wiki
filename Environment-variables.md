In ClusterCockpit most external server URLs and Passwords are configured via environment variables.
These can be set either on container level if using a docker setup or from within the web server configuration.

Standard Symfony environment:
```
APP_ENV=prod #either prod or dev
APP_SECRET=67d829bf61dc5f87a73fd814e2c9f629
APP_DEBUG=1 #give meaningful error feedback instead of plain http code
```

External server setup, adopt to your needs:
```
REDIS_URL=redis://cc-redis
LDAP_URL=ldap://cc-ldap
INFLUXDB_URL=http://cc-influxdb:${INFLUXDB_PORT}
INFLUXDB_TOKEN=${INFLUXDB_ADMIN_TOKEN}. #for InfluxDB V2 client
LDAP_PW=${LDAP_PASSWORD}
DATABASE_URL=mysql://${MYSQL_USER}:${MYSQL_PASSWORD}@cc-db:3306/${MYSQL_DATABASE}
APP_JWT_PRIV_KEY=<YOUR JWT PRIVATE KEY>
APP_JWT_PUB_KEY=<YOUR JWT PUBLIC KEY>
```

The authentication for the GraphQL API is done using JSON Web Tokens. This is done because JWTs allow stateless authentication
which makes the API more parallelizable. They will also be used for authentication with new components such as the
[cc-metric-store](https://github.com/ClusterCockpit/cc-metric-store). The signing algorithm used is [Ed25519](https://ed25519.cr.yp.to/),
a asymmetric public/private key signature system based on elliptic curves.

The keys need to be provided using the environment variables `APP_JWT_PRIV_KEY` and `APP_JWT_PUB_KEY`. The values
need to be Base64 encoded. Here is how to generate a key pair using PHP, assuming the [sodium extension](https://www.php.net/manual/en/book.sodium.php)
(the extension is needed anyways for ClusterCockpit to work) is enabled:

```sh
php <<< '<?php
	$keyPair = sodium_crypto_sign_keypair();
	echo "Priv. Key: ".base64_encode(sodium_crypto_sign_secretkey($keyPair))."\n";
	echo "Pub. Key:  ".base64_encode(sodium_crypto_sign_publickey($keyPair))."\n";
?>'
```
