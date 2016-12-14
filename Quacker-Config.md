## Updating Quacker Config

Make the change in the [quacker-config](https://github.com/StackableRegiments/quacker-config) git repo.

Start the bastion jumpbox.

SSH to quacker.

    $ cd /srv/quackerConfig
    $ git pull

[Reload Quacker Config](https://quacker.stackableregiments.com/reloadXml).

Stop the bastion jumpbox.