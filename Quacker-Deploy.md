Quacker currently does not use semantic versioning (stuck at v0.0.1).

1. SSH to build server.

    $ cd quacker
    $ git pull
    $ ./package.sh

2. SSH to quacker server.

    $ sudo -i
    $ cd /srv/jetty/apps
    $ ./release.sh [gitId]
    $ /srv/init.d/metlx restart