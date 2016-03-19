**THIS WILL INSTALL THE LATEST BLEEDING EDGE CODE FROM MASTER AND CAN POTENTIALLY CAUSE LOSS OF DATA IF THERE IS A BUG. Please [[back up your database|Backups]] if losing data would make you sad.**

Currently, we only build packages for Ubuntu 14.04 x64 and Debian 8 (Jessie) x64. It **might** be possible to install these packages on different versions of Ubuntu/Debian, but we haven't tested that yet.

## Ubuntu 14.04 LTS (Trusty Tahr) x64

```
echo "deb [arch=amd64] http://apt.church.io/ubuntu/nightly trusty main" | sudo tee /etc/apt/sources.list.d/onebody.list
curl https://apt.church.io/gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install onebody
```

## Debian 8 (Jessie) x64

First, log in as root:

```
echo "deb [arch=amd64] http://apt.church.io/debian/nightly jessie main" > /etc/apt/sources.list.d/onebody.list
apt-get update
apt-get install -y curl debian-keyring
curl https://apt.church.io/gpg.key | apt-key add -
apt-get update
apt-get install onebody
```