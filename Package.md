SSH to the dedicated internal build server.

Ensure that the tip of the release branch contains the code to be released, then:

    $ cd analyticalmetlx-release
    $ git pull
    $ ./package.sh

The deployable artifact (war) is created with a filename containing the gitId of the version it was built from.  It is uploaded to stackable-artifacts in Amazon S3 storage.