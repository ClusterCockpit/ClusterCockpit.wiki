## Overview

ClusterCockpit builds on Symfony and therefore sticks to the MVC architecture which is set by the framework. Symfony builds on the [Doctrine](https://www.doctrine-project.org) ORM and the [Twig](https://twig.symfony.com) template engine. In Symfony classes holding state are called entities (```./src/Entity```), classes which implement database queries repositories (```./src/Repository```), and additional logic is provided in terms of services (```./src/Service```). ClusterCockpit provides repositories searching for jobs and repositories querying for metric data. It provides three external user interfaces:
* Web interface
* REST Api
* CLI commands

The main services are:
* **JobCache**: Implements to check, build and drop metric and statistics data cache. Initializes final job objects.
* **PlotGenerator**: Preprocesses data and builds plots.
* **TimeseriesHelper**: Provides routines for downsampling data and scaling time durations to different units. 

![Software Structure](img/ClusterCockpit.png)