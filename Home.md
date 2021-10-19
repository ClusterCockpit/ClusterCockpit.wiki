## Installation

We strongly recommend to use the [cc-docker setup](https://github.com/ClusterCockpit/cc-docker) for testing and development.
There is also an example setup for using docker for a ClusterCockpit production environment including SSL encryption.

### Dependencies
To install and use ClusterCockpit the following dependencies have to be installed:

* PHP 8.0 or newer
* MySQL or MariaDB
* Composer - PHP package manager
* Yarn - Node package manager
* Symfony CLI - Symfony command line tool
* Optional: Apache or Nginx web server
* Optional: InfluxDB time series database
* Optional: Redis object store for caching

### Configure PHP

You need at least PHP 8.0 or higher. Please refer to Google for how to install PHP on your operating system.
The default PHP memory limit is too low for most Symfony applications. You may also need to enable some PHP extensions. Please note that these settings are required to run Symfony at all. Please consult the Symfony documentation for performance optimized PHP settings in production mode.

Please check and if required set or uncomment the following setting in php.ini (Ususally located in /etc/php/php.ini):
```
memory_limit = 1G
```
Symfony requires the following PHP extension which are usually included in the standard PHP installation: curl, iconv, ldap, mysqli, pdo_mysql. Please refer to a Google search how to install PHP extensions on your OS if an extension is missing.

### Install ClusterCockpit outside docker

Symfony applications are operated in so called environments. The `dev` environment is for development and testing and is usually used together with the builtin PHP web server listening on a local port. For production the environment should be switched from `dev` to `prod`. This enables performance optimisations and is usually used together with a web server, as e.g. Apache or Nginx. Below instructions apply to a development setup and are intended to be used by someone developing or testing ClusterCockpit.

1. Clone repository
   You may use
   ```
   $ git clone git@github.com:ClusterCockpit/ClusterCockpit.git
   ```
   or if you have a github account or you can use https:
   ```
   $ git clone https://github.com/ClusterCockpit/ClusterCockpit.git
   ```
   Change to ClusterCockpit directory:
   ```
   $ cd ClusterCockpit
   ```

2. Setup environment
   Please refer to [this](https://github.com/ClusterCockpit/ClusterCockpit/wiki/Environment-variables) documentation on which environment variables have to be set.
   On the command line Symfony supports to setup the environment based a local `.env` files.
   Adopt and extend the existing .env file with a local .env.local file to your environment.
   In production the environment is either set in the web server configuration or e.g. in a docker container.

3. Install PHP dependencies
   It is recommended to install a recent composer locally as described
   [here](https://getcomposer.org/download/). All packages will be installed
   locally in the ClusterCockpit project tree.

   Install Symfony packages for development:
   ```
   $ composer install --no-scripts  --optimize-autoloader
   ```
   Or install Symfony packages for production:
   ```
   $ composer install  --no-dev  --no-scripts  --optimize-autoloader
   ```

4. Install node dependencies and build frontend assets

   Install all node packages:
   ```
   $ yarn install
   ```

   Build assets for development:
   ```
   $ yarn encore dev
   ```

   Or build assets for production:
   ```
   $ yarn encore production
   ```

## Setup and Configuration

ClusterCockpit requires the following configuration:

* [[Environment variables]]
* [[Database initialisation]]
* [[Symfony configuration]]
* [[Cluster meta information|Datasource cluster]] including metric configuration
* [[Legal texts and branding]] 
* [[Ldap setup]] 

and the following data sources:
* [[Job meta information|REST-Api-Job-control]]
* [[User data|Datasource user]] for ldap user login
* [[Node metric data|Datasource metric]]

## Common tasks
* Investigate [[REST API Documentation]].
* [[Add new user]]
* [[Create API token]] for REST API authentication.

## NOTICES

* There exists a configuration option to anonymize user names for demo purposes. Please note that if you set this option to true the user links in the web frontend are broken!

