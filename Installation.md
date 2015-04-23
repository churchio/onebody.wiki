We have many different ways to install OneBody, based on your expertise/needs. Choose your own path:

|Method|Difficulty|Time Needed|Advantage|
|------|----------|-----------|---------|
|[DigitalOcean (automated)](http://installer.71m.us/install?url=https%3A%2F%2Fgithub.com%2Fchurchio%2Fonebody)|Easy|~ 10mins|Just two clicks|
|[[Amazon EC2 (AMI)|Amazon AMI]]|Easy|~ 5mins|Leverage Amazon's infrastructure|
|[[OVF (VirtualBox/VMWare)|Virtual Appliance]]|Easy|~ 5mins*|Use your existing virtualization infrastructure|
|[[Docker|Installation with Docker]]|Moderate|~ 10mins|Great if you know Docker|
|[[Manual|Manual Installation]]|Advanced|~ 1hr|Full control over your machine|
|[[Capistrano|Deployment with Capistrano]]|Advanced|~ 20mins|Automate your deployment and future upgrades|

*not counting the time to download the file

If you're not sure which way to go, or if you have any trouble, [hop in the chat room](https://gitter.im/churchio/onebody) and ask for help!

## Unofficial Hosting Options

* [Terminal.com Snapshot](https://www.terminal.com/snapshot/f462ad11768565ed5ed2ed6d2b036fb6b92dce8424764ef1642a11e68cb0f47d) - Run OneBody in your own Terminal.com computing environment **NOTE: there have been reports that image uploads are broken with this third-party provider. We're not sure what's up with that. :-(**

## Hardware Requirements

OneBody needs to be installed on a server with at least 1 GB of memory and enough free disk space to accommodate your community's needs. We recommend at least 1 GB of disk space per 100 users, but your needs may be different. (The user database is usually quite small, but documents and photos can take up a lot of disk space, so plan accordingly.)

Unfortunately, OneBody **cannot be installed on "shared hosting"** due to the very specific software requirements. You'll need a dedicated server or Virtual Private Server (VPS) to get everything running. We recommend DigitalOcean, Amazon EC2, or your own in-house hardware.

## How to Upgrade

Based on how you chose to **install** OneBody, there is a different method for how you should go about upgrading your installation.

|Installation Method|How to Upgrade|
|-------------------|--------------|
|DigitalOcean, Amazon EC2, OVF, Manual|[instructions for manually upgrading](https://github.com/churchio/onebody/wiki/Manual-Installation#how-to-upgrade)|
|Docker|[special instructions for rebuilding your Docker container](https://github.com/churchio/onebody/wiki/Installation-with-Docker#upgrading-onebody)|
|Capistrano|`cap deploy` :-)|

Alternatively, if you'd rather install OneBody from a fresh download (using any of the techniques at the top of this page), you can then [[Upgrade by Copying Data]] from your old install to the new one.