## Overview

Install one eXist-DB instance for each application you develop with Oppidum and use the following folders :

* `/usr/local/{application}/lib` : your EXIST_HOME for eXist-DB code and libraries  
* `/usr/local/{application}/data` : for database data and journal files (configured in _EXIST_HOME/conf.xml_)
* `/usr/local/{application}/logs` : for execution traces (configured in _EXIST_HOME/log4j.xml_)

For each installation you need to configure a different port (configured in _EXIST_HOME/tools/jetty/etc/jetty.xml_).

## Installation

Get the installer from [eXist-DB releases ](http://sourceforge.net/projects/exist/files/Stable/) or directly from [eXist-db-2.2](https://bintray.com/existdb/releases/exist/2.2/view)

Use the headless command line installer (e.g. with _eXist-db-setup-2.2.jar_) :

    java -jar /path/to/eXist-db-setup-2.2.jar -console

Then answer the questions in the interactive shell (this will generate the correct Java path initialization in the command line utility scripts in `EXIST_HOME/bin` which are used to start and stop the database, and it will also correctly generate an `EXIST_HOME/conf.xml` configuration with `journal-dir` and `files` attributes pointing to the desired location for database data and journal files).

Then edit `log4j.xml` to set the location path for the execution trace files

Then edit `tools/jetty/etc/jetty.xml` to set the port if you decide to change it.

In addition, if you have changed the default port, it is wised to update it in the following configuration files also in EXIST_HOME : `client.properties`, `backup.properties`.

And that's it, start and stop eXist-DB with :

    cd /usr/local/{application}/lib
    ./bin/startup.sh &
    ./bin/shutdown -p {admin password}

Getting use to the command line way of installing and controlling eXist-DB is very convenient if you adopt the same conventions on your production servers, then you minimize the impedance mismatch when you have to switch from your development environment to your production environment.
