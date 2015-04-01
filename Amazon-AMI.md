We've used Packer.io to build an Amazon AMI (two actually), which you can use to build an instance on Amazon EC2 in moments!

|AMI ID      |Region                   |OneBody Version|
|------------|-------------------------|---------------|
|ami-7257611a|us-east-1 (N. Virginia)  |3.4.0          |
|ami-9d0dedd9|us-west-1 (N. California)|3.4.0          |

![Amazon EC2 AMI](http://church.io/docs/img/ec2_ami.png)

## Notes For EC2
 * You will need to create a security rule to allow http web traffic  
 * Then apply the security rule to your instance


## Details

* The AMI is built from a stock Ubuntu 14.04 AMI.
* Username for logging in on the terminal is `ubuntu`.

## Upgrading

Use the same [instructions for upgrading a manual install](https://github.com/churchio/onebody/wiki/Manual-Installation#how-to-upgrade).

## Previous Releases

|AMI ID      |Region                   |OneBody Version|
|------------|-------------------------|---------------|
|ami-32f3d55a|us-east-1 (N. Virginia)  |3.3.0          |
|ami-816582c5|us-west-1 (N. California)|3.3.0          |
|ami-32ed595a|us-east-1 (N. Virginia)  |3.2.0          |
|ami-55f8f010|us-west-1 (N. California)|3.2.0          |
|ami-327dd45a|us-east-1 (N. Virginia)  |3.1.1          |
|ami-5fa0a91a|us-west-1 (N. California)|3.1.1          |