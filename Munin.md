## Install

    $ sudo yum install munin-node
    $ sudo -i
    $ cd /etc/munin
    $ vi munin-node.conf

## Configure:

To allow Quacker to access this munin node:

    cidr_allow 172.31.0.0/16