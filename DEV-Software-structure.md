ClusterCockpit builds on Symfony and therefore sticks to the MVC architecture set by the framework. Symfony builds on the [Doctrine](https://www.doctrine-project.org) ORM and the [Twig](https://twig.symfony.com) template engine. In Symfony classes holding state are called entities (```./src/Entity```), classes which implement database queries repositories (```./src/Repository```), and additional logic is provided in terms of services (```./src/Service```).

ClusterCockpit provides three external user interfaces:
* Web interface (```./src/Controller```)
* REST Api (```./src/Controller/API```)
* CLI commands (```./src/Command```)

It provides repositories searching for jobs and repositories querying for metric data. For metric data currently only the Doctrine backend using a table in the default SQL repository is supported. Other metric data backends are planned and currently developed: Separate SQL table, InfluxDB.

Main services are:
* **JobCache**: Implements to check, build and drop metric and statistics data cache. Initializes final job objects.
* **PlotGenerator**: Preprocesses data and builds plots.
* **TimeseriesHelper**: Provides routines for downsampling data and scaling time durations to different units.
* **Configuration**: Central configuration object holding config keys. This is still work in progress. 

The plotting backend can be exchanged, still currently only plotly is fully implemented and tested. The colormap used for line plots can be configured. At the moment three types of plots are supported: line plots, scatter plots and polar plots.
 
![Software Structure](img/ClusterCockpit.png)