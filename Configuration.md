In order to configure the database, usernames and passwords it is neccessary to create a properties file and point prolod to this file via a system property. You can find a default configuration in _src/de/hpi/fgis/ldp/config_.

## Eclipse

Edit the launch configuration and add as _vm argument_:

`-Dprolod.properties=<file>`

## Tomcat
### Windows
create a file _bin/setenv.bat_ in the tomcat directory and insert the following:

`set CATALINA_OPTS=%CATALINA_OPTS% -Dprolod.properties=<file>`

### Linux
create a file _bin/setenv.sh_ in the tomcat directory and insert the following:

`export CATALINA_OPTS="$CATALINA_OPTS -Dprolod.properties=<pathtofile><file>"`

TODO: link to internal hpi config