## Overview

ClusterCockpit builds on Symfony and therefore sticks to the MVC architecture which set by the framework. Symfony builds on the [Doctrine](https://www.doctrine-project.org) ORM and the [Twig](https://twig.symfony.com) template engine. In Symfony classes holding state are called entities (```./src/Entity```), classes which implement database queries repositories (```./src/Repository```), and additional logic is provided in terms of services (```./src/Service```).

![Software Structure](/img/ClusterCockpit.png)