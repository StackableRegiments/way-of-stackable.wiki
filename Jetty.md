Jetty is used as a web server for the MeTL Lift application.  When developing locally it is run embedded, but on the AWS instances it hosts deployed WARs.

# Migrating 9.3 to 9.4

- Backup the server (snapshot to an AMI).
- Download the Jetty zip (eg `9.4.6.v20170531` from [Jetty download page](http://www.eclipse.org/jetty/download.html)).

Jetty runs from `/srv/jetty`.  This is a symlink to `/srv/jetty-distribution-9.x`.  

- Unzip the Jetty zip to a parallel directory in `/srv` for the new distribution.  Don't update the symlink yet.
- Copy the following from the old jetty dir to the new one:
  - `/apps` holds the WAR as well as the release script for downloading new versions from S3
  - `/appConf` holds the application config
  - `/webApps` holds `context.xml` that directs Jetty to the WAR in `/apps`
  - `/etc` holds Jetty configuration.  Rename the existing `/etc` directory to `/etc-original` first.
- Create in the new jetty dir:
  - `/ssl` is a symlink to `../ssl`
  - `/tmp` holds temporary files.
- Change the ownership to `metl` with `chmod metl:metl -R *`

Reference: [Jetty upgrade notes](http://www.eclipse.org/jetty/documentation/current/upgrading-jetty.html)