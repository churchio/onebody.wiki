We've used Packer.io to build an Amazon AMI (two actually), which you can use to build an instance on Amazon EC2 in moments!

|AMI ID      |Region                   |OneBody Version            |
|------------|-------------------------|---------------------------|
|ami-8dfb719b|us-east-1 (N. Virginia)  |**3.8.0 (current version)**|
|ami-940b2ef4|us-west-1 (N. California)|**3.8.0 (current version)**|
|ami-c63b9dd0|us-east-1 (N. Virginia)  |3.7.0                      |
|ami-d07f26b0|us-west-1 (N. California)|3.7.0                      |

![Amazon EC2 AMI](http://church.io/docs/img/ec2_ami.png)

## Details

* The AMI is built from a stock Ubuntu 16.06 AMI.
* Username for logging in on the terminal is `ubuntu`.

## Security Rule

You will need to create a security rule to allow http web traffic and apply it to your instance.

## Upgrading

Use the same [instructions for upgrading a deb package](https://github.com/churchio/onebody/wiki/Install-Deb-Package-%28Debian-and-Ubuntu%29#how-to-upgrade).