## Install

    $ sudo yum install munin-node

## Configure:

To allow Quacker to access this munin node:

    $ sudo -i
    $ cd /etc/munin
    $ vi munin-node.conf

    cidr_allow 172.31.0.0/16