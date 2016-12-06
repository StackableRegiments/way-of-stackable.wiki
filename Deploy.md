SSH to the target server.

Download the new artifact:

    $ sudo -i
    $ cd /srv/jetty/apps
    $ ./release.sh <<gitId>>

If any config needs to be updated:
 
    $ cd /srv/jetty/appConfig
    $ vi configuration.xml 

Restart the server with the new artifact (and configuration if updated):

    $ /srv/init.d/restart
    