## Overview

Install one eXist-DB instance for each application you develop with Oppidum and use the following folders :

* `/usr/local/{application}/lib` : your EXIST_HOME for eXist-DB code and libraries  
* `/usr/local/{application}/data` : for database data and journal files (configured in _EXIST_HOME/conf.xml_)
* `/usr/local/{application}/logs` : for execution traces (configured in _EXIST_HOME/log4j.xml_)

For each installation you need to configure a different port (configured in _EXIST_HOME/tools/jetty/etc/jetty.xml_ or in _EXIST_HOME/tools/jetty/etc/jetty-http.xml_ since eXist-3).

## Installation

Get the installer from [eXist-DB releases ](http://sourceforge.net/projects/exist/files/Stable/) or directly from [eXist-db-2.2](https://bintray.com/existdb/releases/exist/2.2/view)

### Installation notes for eXist-1.4.3

Get the installer file `eXist-setup-1.4.3-rev17131.jar`

For the headless command line installation following the convention above :

    sudo java -jar eXist-setup-1.4.3-rev17131.jar 
       -p /usr/local/{application}/lib

Then do not forget to set file permissions so that you can execute and update files in the eXist-DB installation folder :

    sudo chown -R {user}:{group} /usr/local/{application}

Note that on Max OS X you should be in the _staff_ group by default

From this point you can leave all the default configuration options and directly start the database with :

    cd /usr/local/{application}/lib
    ./bin/startup.sh &

Then point your browser to [http://localhost:8080/exist](http://localhost:8080/exist)

To stop the database :

    cd /usr/local/{application}/lib
    ./bin/shutdown.sh -p {admin password}

If you want to change the location of the database and journal files as suggested above, you must edit the `/usr/local/{application}/lib/conf.xml` file and find the _files_ attribute declaration to set it to `files="/usr/local/{application}/data"`. Same for the _journal_dir_ attribute that you must set to `journal-dir="/usr/local/{application}/data"`.

If you want to change the location of the logs file (execution traces) as suggested above, then you should edit the `/usr/local/{application}/lib/log4j.xml` file and replace everywhere `${exist.home}/webapp/WEB-INF/logs` with `/usr/local/{application}/logs` (there are 10 substitutions).`

Edit `/usr/local/{application}/lib/tools/jetty/etc/jetty.xml` to set the port if you decide to change it.

Every time you update `conf.xml`or `log4j.xml` or `jetty.xml` you must stop and start again the database for the configuration changes to take effects.

### Installation notes for eXist-2.2 or superior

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

### Installation to be run by the linux daemon

It uses [Tanuki Java Service Wrapper](http://wrapper.tanukisoftware.com/doc/english/download.jsp) which is embedded inside eXist-DB in `tools/wrapper`.

For using it with eXist-1.4.3 you may need to upgrade the service wrapper to the Community Edition 3.5.24. Since this is an old version it is available in the [ Historic Releases ](http://wrapper.tanukisoftware.com/doc/english/versions.jsp) section. 

Select the 32 bits or 64 bits version that fits your JVM and your operating system.

To upgrade the service wrapper proceed with the following steps :

1. untar the archive (e.g. _wrapper-linux-x86-64-3.5.24.tar_)
2. copy `wrapper-linux-x86-64-3.5.24/bin/wrapper` to `EXIST_HOME/tools/wrapper/bin` (this is an executable)
3. copy `wrapper-linux-x86-64-3.5.24/lib/libwrapper.so` to `EXIST_HOME/tools/wrapper/lib`
4. copy `wrapper-linux-x86-64-3.5.24/lib/wrapper.jar` to `EXIST_HOME/tools/wrapper/lib`

The wrapper is configured both in `tools/wrapper/conf/wrapper.conf` and in `tools/wrapper/bin/exist.sh`. Note that there may be some limitations to the number of version increments you can make for a given eXist-DB version  since the syntax of the _wrapper.conf_ file provided with eXist-DB may also be dependent on the service wrapper version.

Note that I failed to run eXist-1.4.3 with the service wrapper on a Debian 8 server, I had to upgrade to eXist-2.2 which embeds a newer version of the wrapper.

