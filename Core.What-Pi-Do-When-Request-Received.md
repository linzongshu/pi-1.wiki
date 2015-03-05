### Dispatch entrance script

* match `api/...` -> www/api.php
* match `admin/...` -> www/admin.php
* match `feed/...` -> www/feed.php
* else -> www/index.php

What do these scripts do:
* Define engine class type
* Enabled boot, make it as request process other than Pi APIs pro

### Boot Initialization

* Config var, lib, host path
* Define namespace
* Autoloader
* System configuration
* Code storage

### Boot Start

* Bootstrap (Pi\Application\Engine\AbstractEngine)
  * Services defined in configuration file
  * Resources defined in configuration file
    * Router Service (Zend\Mvc\Router\Http\TreeRouteStack)
  * Initialize application instance
    * ServiceManager
    * EventManager
    * Request
    * Response
  * Application boot (Zend\Mvc\Application)
    * Attach listeners @see Attach Listenser
    * MvcEvent
    * Trigger EVENT_BOOTSTRAP

### Services Created During Execution
* Application -> Pi\Mvc\Service\ApplicationFactory -> Pi\Mvc\Application
* Router -> Zend\Mvc\Router\Http\TreeRouteStack