## Updating Quacker Config

Make the change in the [quacker-config](https://github.com/StackableRegiments/quacker-config) git repo.

Start bastion jumpbox instance.

SSH to quacker.

    $ cd /srv/quackerConfig
    $ git pull

[Reload Quacker Config](https://quacker.stackableregiments.com/reloadXml).

Stop jumpbox instance.