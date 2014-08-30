Here's how we tag and build a new release of OneBody:

1. Update the `VERSION` file in the root of the repo with the new version number. Commit that with the message "Release x.x.x" (where `x.x.x` is the version number).

2. Tag the release:

    ```bash
    git tag x.x.x -m "Release x.x.x"
    ```

3. Push to GitHub:

    ```bash
    git push
    git push --tags
    ```

4. Point the "stable" tag to the latest tag:

    ```bash
    git tag -d stable
    git push origin :stable
    git tag stable
    git push --tags
    ```

5. Update [the release on GitHub](https://github.com/churchio/onebody/releases) with notable changes (I usually use `git log previous..current` to see list of all changes):

6. Build the OVF:

    ```bash
    cd build
    packer build -only=virtualbox-iso packer.json
    ```

    Now zip the resulting files with the name `onebody-x.x.x.zip` and push to the [downloads.church.io](http://downloads.church.io) site.

7. Build the AMI:

    ```bash
    AWS_ACCESS_KEY=your-access-key AWS_SECRET_KEY=your-access-secret packer build -debug -only=amazon-ebs packer.json
    ```

    Make the resulting AMI "public". **Next steps TBD.**

8. Update the [[ManualInstallation]] page with the latest version number (there are two places where the version number is shown on that page).

9. Announce on:

    * [Twitter](https://twitter.com/church_io)
    * [Google Group](http://groups.google.com/group/churchio)
    * IRC Topic