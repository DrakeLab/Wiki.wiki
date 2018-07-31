# Command-line cheat sheet

The user `drakelab` has the ability to install and remove software. This can be done using the graphical menus, but often it is faster to enter commands in a terminal. Any commands that modify system-wide files will should be prefixed by `sudo`, which may prompt you to enter the password for `drakelab`. 

1. To update the list of available packages, enter ``sudo apt-get update``.
1. To search for available packages, use ``apt-caches``. For example, to see if there is a jags package available, use ``apt-cache search jags``. 
1. To install an available package, use ``apt-get install``. For example, to install the jags package, enter ``sudo apt-get install jags``.
1. To remove a package, use ``apt-get remove``. For example, to remove the jags package, enter ``sudo apt-get remove jags``.
1. To update _all_ of the system's packages to the version found at the last ``apt-get update``, enter ``sudo apt-get upgrade``. To update packages and also allow packages to be removed and installed to handle changes in dependencies, enter ``sudo apt-get dist-upgrade``.
