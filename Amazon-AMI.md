We've used Packer.io to build an Amazon AMI (two actually), which you can use to build an instance on Amazon EC2 in moments!

|AMI ID      |Region                   |OneBody Version            |
|------------|-------------------------|---------------------------|
|ami-f7ae6ee1|us-east-1 (N. Virginia)  |**3.6.0 (current version)**|
|ami-d9603cb9|us-west-1 (N. California)|**3.6.0 (current version)**|
|ami-0635376c|us-east-1 (N. Virginia)  |3.5.0                      |
|ami-39b0c259|us-west-1 (N. California)|3.5.0                      |

![Amazon EC2 AMI](http://church.io/docs/img/ec2_ami.png)

## Details

* The AMI is built from a stock Ubuntu 14.04 AMI.
* Username for logging in on the terminal is `ubuntu`.

## Security Rule

You will need to create a security rule to allow http web traffic and apply it to your instance.

## Upgrading

Use the same [instructions for upgrading a manual install](https://github.com/churchio/onebody/wiki/Manual-Installation#how-to-upgrade).