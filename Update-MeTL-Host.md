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


