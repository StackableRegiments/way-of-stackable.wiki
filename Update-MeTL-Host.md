## Create Image

An Amazon Machine Image (AMI) is created as a backup.

1. Instances | Image | Create Image
2. Set the name of the image
3. Check "no reboot" if this should be a hot-image (not recommended).
4. Leave the rest of the settings as default.

## Execute Distro Upgrades

Login to the server.

    $ sudo yum update

If there were any kernel updates:

    $ sudo shutdown -r now

## Upgrade Java

## Upgrade Jetty

Download new version of jetty.

    $ wget https://[jetty-url]
    $ tar -xvf jetty-[version]

Create new jetty directory.

    $ cd /srv
    $ sudo mv ~/jetty-[version] .
    $ sudo cp jetty/appConf jetty-[version]
    $ sudo cp jetty/apps jetty-[version]
    $ sudo cp jetty/webapps/context.xml jetty-[version]/webapps
    $ sudo mkdir jetty-[version]/temp
    $ chown -R metl:games jetty-[version] 
    
Repoint `jetty` symlink.

    $ rm jetty
    $ ln -s jetty jetty-[version]