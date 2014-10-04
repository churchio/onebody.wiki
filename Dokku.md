First, create a new Droplet with at least 1 GB memory, using the "Dokku" one-click application installer. Take note of the IP address of your new host, and then:

```
ssh root@IP_ADDRESS_OF_YOUR_HOST
ssh-keygen
cat ~/.ssh/id_rsa.pub | sshcommand acl-add dokku root
cd /var/lib/dokku/plugins/
git clone --recursive https://github.com/Kloadut/dokku-md-plugin mariadb
cd mariadb/dockerfiles
git checkout master
dokku plugins-install
cd
git clone git://github.com/churchio/onebody.git
cd onebody
git remote add deploy dokku@localhost:members.mychurch.org
git push deploy master
dokku mariadb:create members.mychurch.org
dokku run members.mychurch.org rake db:migrate
dokku config:set members.mychurch.org SECRET_TOKEN=change-me-or-you-will-suffer SERVE_ASSETS=true
```

**Be sure to change the part that says `change-me-or-you-will-suffer`!**