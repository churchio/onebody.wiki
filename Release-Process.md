## Release!

Here's how we tag and build a new release of OneBody:

1. Update the `VERSION` file in the root of the repo with the new version number.

1. Update the `CHANGELOG.md` file in the root of the repo with a broad overview of features and bug fixes, and (if applicable) any release-specific upgrade instructions. (I usually use `git log previous..HEAD --oneline` to see list of all changes.)

1. Commit with the message "Release x.y.z" (where `x.y.z` is the version number).

1. Tag the release:

    ```bash
    git tag x.y.z -m "Release x.y.z"
    ```

1. Push to GitHub:

    ```bash
    git push
    git push --tags
    ```

1. Point the "stable" tag to the latest tag:

    ```bash
    git tag -d stable
    git push origin :stable
    git tag stable
    git push --tags
    ```

1. Update [the release on GitHub](https://github.com/churchio/onebody/releases) with changes you put in `CHANGELOG.md`:

1. Build Debian/Ubuntu package:

    ```bash
    ssh root@cube.71m.us
    ./build_onebody_nightly
    rsync -avz onebody/build/deb/out/ root@tripoli.71m.us:~/debs/
    ```

    ```bash
    ssh root@tripoli.71m.us
    reprepro -b /var/repositories/ubuntu/stable includedeb trusty ~/debs/ubuntu-14.04/*.deb
    reprepro -b /var/repositories/ubuntu/stable includedeb xenial ~/debs/ubuntu-16.04/*.deb
    reprepro -b /var/repositories/debian/stable includedeb jessie ~/debs/debian-8/*.deb
    ```

1. Build the OVF:

    ```bash
    cd build
    rm -rf output-virtualbox-iso
    packer build -on-error=abort -only=virtualbox-iso packer.json
    cd output-virtualbox-iso
    zip onebody-x.y.z-1.zip onebody-disk001.vmdk onebody.ovf
    rsync -avzP --partial *.zip root@church.io:/var/www/statics/church.io/downloads/onebody/virtual-appliance/
    cd ..
    ```

1. Build the AMI:

    ```bash
    AWS_ACCESS_KEY=your-access-key \
    AWS_SECRET_KEY=your-access-secret \
    packer build -only=amazon-ebs -var 'version=x.y.z' packer.json
    ```

    (Replace `x.y.z` with the current version number.)

    Log into the Amazon web console [here](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Images:sort=name) and make **both** of the resulting AMIs "public".

    Copy the AMI identifiers and update the [[Amazon AMI]] wiki page.

1. Update the latest version number on the following wiki pages:
    * [[Manual Installation]]

1. Announce on:

    * [Twitter](https://twitter.com/church_io)
    * [Google Group](http://groups.google.com/group/churchio)
    * Slack topic (optional)

1. Update `VERSION` file with next version + `-pre`, e.g.:

    ```
    x.y.z-pre
    ```

    ...and commit to master.