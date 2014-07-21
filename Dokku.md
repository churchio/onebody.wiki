First, create a new Droplet with at least 1 GB memory, using the "Dokku" one-click application installer. Take note of the IP address of your new host, and then:

```
ssh root@IP_ADDRESS_OF_YOUR_HOST
echo members.mychurch.org > /home/dokku/VHOST (change the domain name for your own)
docker pull base
ssh-keygen (enter defaults)
cat ~/.ssh/id_rsa.pub | sshcommand acl-add dokku root
cd /var/lib/dokku/plugins
git clone https://github.com/Kloadut/dokku-md-plugin mariadb
dokku plugins-install
cd
git clone git://github.com/churchio/onebody.git
cd onebody
git remote add deploy dokku@localhost:onebody
git push deploy master (if you get an error saying "gzip: stdin: unexpected end of file", then run this command again)
dokku mariadb:create onebody
dokku run onebody rake db:migrate
dokku config:set onebody SECRET_TOKEN=change-me-or-you-will-suffer SERVE_ASSETS=true
```

**Be sure to change the part that says `change-me-or-you-will-suffer`!**