We use a dedicated internal build server to create deployment artifacts.  After logging on:

    $ cd analyticalmetlx-release
    $ git pull
    $ ./package.sh

The deployable artifact (war) is created with a filename containing the gitId of the version it was built from.