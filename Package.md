# Overview

Create a deployable artifact for a release version.

# Process

SSH to the dedicated internal build server, then:

    $ cd analyticalmetlx-release
    $ git pull

Verify that the release tag is present in the working copy, then:

    $ ./package.sh

The deployable artifact (war) is created with a filename containing the gitId of the version it was built from (eg **metlx-[gitId].war**).  It is uploaded to stackable-artifacts in Amazon S3 storage.