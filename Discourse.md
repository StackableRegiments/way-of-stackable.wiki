Discourse is an open source forum, available at [http://discourse.org].

# Installing

## Docker

Create a new small AWS instance.  2GB memory is plenty.

    sudo yum install -y docker
    sudo yum install -y git
    sudo service docker start

Add the `ec2-user` user to the docker group.

    sudo usermod -a -G docker ec2-user

Log out and in again to get the new group.

Test the ability to run docker without root.

    docker info

## Discourse