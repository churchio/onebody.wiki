Choose your path:

* [Install with Docker](#install-with-docker)
* [Install Manually](#install-manually)
* [Deploy with Capistrano](#deploy-with-capistrano)

If you have any trouble, [jump in IRC](https://webchat.freenode.net/?channels=#church.io) and ask for help!

## Install with Docker

Operating System: Linux (Ubuntu recommended)

**This technique is experimental** (Actually, Docker is stable production quality software, however my (Tim's) understanding of it isn't quite), so your mileage may vary.

**There is a video screencast of this process [here](https://www.youtube.com/watch?v=Qk2lKArhlyE).**

1. Get a dedicated server or Virtual Private Server (VPS) running 64-bit Ubuntu Linux and install Docker on it. Make sure it has at least **1 GB of RAM** (I haven't seen 512 MB option work yet, though it may be possible).

    The absolute easiest and quickest is to sign up at [DigitalOcean](https://www.digitalocean.com/?refcode=10392bfe8401) (FYI that link contains Tim's referral code) and use their one-click Docker install option.

2. `ssh root@IP_OF_YOUR_HOST`, then type this:

        apt-get install -y ruby
        git clone git://github.com/churchio/onebody.git && cd onebody
        git checkout 3.1.1
        script/docker/bootstrap

    The bootstrap command does roughly the following (in case you want/need to run the commands yourself):

        apt-get install pwgen
        cp config/database.yml{.docker-example,}
        sed "s/SOMETHING_RANDOM_HERE/$(pwgen -s -1 100)/" config/secrets.yml.example > config/secrets.yml
        docker run -d --name="onebody-data" -p 127.0.0.1:3306:3306 -v /var/data/onebody/db:/data -e USER="onebody" -e PASS="$(pwgen -s -1 16)" paintedfox/mariadb
        docker build -t onebody .
        docker run -t -i --rm --link onebody-data:db onebody bundle exec rake db:create db:migrate
        docker run --name="server" -d --link onebody-data:db -v /var/data/onebody/files:/data -p 80:3000 onebody /server
        docker run --name="worker" -d --link onebody-data:db -v /var/data/onebody/files:/data onebody /worker -c

3. Now visit your site at `http://IP_OF_YOUR_HOST` and set it up!

   Of course, it would be preferable to set up DNS for your host so you can have a nice address.

4. Set up email, using our [MailgunEmailSetup](https://github.com/churchio/onebody/wiki/MailgunEmailSetup) instructions.

### Restart Issues

Docker 1.1.1 isn't restarting the containers on boot of the host machine due to a bug :-(

To start them back up:

```
docker start onebody-data
docker start server
docker start worker
```

This should be fixed once Digital Ocean upgrades to Docker 1.1.2.

### Accessing Logs

To see your Rails logs:

```
cd /var/data/onebody/files/logs
tail -f production.log
```

This will let you "tail" the log. If you're encountering an "Oops, something went wrong" error on the site, this is the best way to get some insight into what went wrong.

### Backing Up

All the data is stored in `/var/data/onebody`. Backing up that folder should be sufficient, though a real database dump to SQL would be a bit safer. For that:

```
docker run --rm -i -t --link onebody-data:db -v /var/data/onebody/files:/data onebody bash
> mysqldump -h "$DB_PORT_3306_TCP_ADDR" -u "$DB_ENV_USER" -p "$DB_ENV_PASS" onebody > /data/onebody.sql
> exit
```

### Upgrading OneBody

Replace `NEW_VERSION_NUMBER` below with the latest version number from the [Releases page](https://github.com/churchio/onebody/releases).

```
cd onebody
git fetch origin
git checkout NEW_VERSION_NUMBER
```

If upgrading from version 3.0.0 to 3.1.x, you'll need to add `secret_key_base` to your `secrets.yml` file. See `secrets.yml.example`.

Then:

```
docker build -t onebody .
docker run -t -i --rm --link onebody-data:db onebody bundle exec rake db:migrate
docker stop server
docker rm server
docker run --name="server" -d --link onebody-data:db -v /var/data/onebody/files:/data -p 80:3000 onebody /server
docker stop worker
docker rm worker
docker run --name="worker" -d --link onebody-data:db -v /var/data/onebody/files:/data onebody /worker -c
```

### Getting a shell prompt "inside" the container

Actually, you can't. But you can create a new, temporary container and get a bash prompt inside that. Since you have access to the same database and same shared files, it's virtually the same.

```
docker run -t -i --rm --link onebody-data:db -v /var/data/onebody/files:/data onebody bash
onebody@720ea80a0be5:/var/www/onebody$ bundle exec rails console
irb(main):001:0> Person.first.email
=> "tim@timmorgan.org"
```

## Install Manually

Operating System: Linux (Debian/Ubuntu recommended)

First, a word of warning: OneBody is not a PHP app that can be FTP'd to a cheap web host. You *will* need a dedicated Linux server (or Virtual Private Server) with 1 Gb of memory and *root shell access*.

If you don't feel comfortable logging into a web server from the console, typing lots of commands, reading the output, Googling error messages, and generally troubleshooting the whole process, then please don't try this. If you don't have an hour to spare, then don't try to rush it, as it will only end in frustration—It would be better for you find a consultant on freelancer.com or oDesk and pay them to do it.

On the other hand, if you're a I.T/sysadmin/hacker with guts, then please proceed to our 18 easy steps!

*If you're logged in as the `root` user, then everywhere you see `sudo` below, you can pretend it's not there (don't type it).*

1. Get a Linux server with Debian or Ubuntu on it. If you are using RedHat/CentOS or SuSE or something else "enterprise" worthy, you're kinda on your own.

2. Install all this software first: `sudo apt-get install -y vim build-essential curl libreadline-dev libcurl4-openssl-dev nodejs git mysql-server libmysqlclient-dev libaprutil1-dev libapr1-dev apache2 apache2-threaded-dev libapache2-mod-xsendfile imagemagick`

    That command is for Debian/Ubuntu; if you're using another Linux distro, you'll need to find and install the same packages (possibly different names) using your distro's package management tool.

3. Install Ruby 2.1.2 or higher. It's doubtful your Linux distro has such a new release, so you'll need to install from source. Then follow [the instructions here](https://www.ruby-lang.org/en/installation/#building-from-source) for compiling Ruby.

    Don't move on from this step until you can type `ruby --version` and see "ruby 2.1.2" in your console.

4. `cd /var/www`, then type `git clone git://github.com/churchio/onebody.git && cd onebody`. This will put the latest and greatest, bleeding edge OneBody code in the `/var/www/onebody` directory.

    Now, it's recommened you switch to a tagged release of OneBody, which you can do with the command `git checkout 3.1.1` (that is the latest version as of the last time Tim remembered to update this page, but may not be *the* latest, so check out a [list of releases here](https://github.com/churchio/onebody/releases)).

5. Make sure Apache will be able to write tmp files and logs and such: `mkdir -p tmp/pids log public/system` and `chmod -R 777 tmp log public/system`.

6. Now, create your database: `mysql -u root -e "create database onebody default character set utf8 default collate utf8_general_ci; grant all on onebody.* to onebody@localhost identified by 'onebody';"`

    If you get an error about access being denied, then you may need to use `mysql -u root -p -e "..."` and enter your root password.

    You'll notice we set the username and password to "onebody" and "onebody". That is ok, as long as you: 1) trust all the users logging into this Linux server (or you're the only one), and 2) do not grant access to users outside of localhost (notice the `onebody@localhost` part). If you cannot answer yes to both of those questions, then please change the password to something else (you'll just need to change it also in the `config/database.yml` file in the next step) and make sure `/var/www/onebody` is not accessible to those devious users you let on your server. :-)

7. `cp config/database.yml{.example,}`

    If you used something other than "onebody" for your MySQL password, then change it appropriately in this file using vim or nano or another text editor.

8. `bundle install --deployment`

    Do not continue if you get an error saying something could not be downloaded/compiled/installed. There may be other development packages that need to be installed here, like "libxml", so read the errors carefully, install the needed stuff, then come back and run this command again.

9. `cp config/secrets.yml{.example,} && vim config/secrets.yml` and add a random secret token to the "production" section.

    (You can use `rake secret` to generate a new random secret, or just make up something really long and random by smashing your head on the keyboard.)

10. `RAILS_ENV=production rake db:migrate`

    Watch the output! Don't move on if you see an error on the screen.

11. `RAILS_ENV=production rake assets:precompile` to prepare all the CSS and JavaScript files.

12. Read [this help document about installing Passenger](https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#installation).

    Do *not* install using `apt-get` as it will install an older version of Ruby. Do this:

    `sudo gem install passenger` then `sudo passenger-install-apache2-module`.

    Read the screens! If there are other dependencies you need, the Passenger install will tell you here. Don't move on until you see this process complete successfully.

13. Now write your Apache module config.

    Run `passenger-install-apache2-module --snippet` and copy it. Create a new file in `/etc/apache2/conf-enabled/passenger.conf` or `/etc/apache2/conf.d/passenger.conf` and paste the snippet you copied.

    Now restart Apache: `sudo service apache2 restart`.

    Before you continue, make sure passenger is loaded by typing: `apachectl -M | grep passenger`. If you don't see "passenger_module", then don't continue on, as Passenger isn't loading properly. Consult the Passenger install guide for further help.

14. Now we basically have to assume you're on Ubuntu or Debian, because every Linux distro does this differently. The goal here is to edit the default vhost (or create a new vhost) and point the DocumentRoot to the `onebody/public` folder.

    For Debian, that looks something like this: `vim /etc/apache2/sites-available/default` and change the DocumentRoot to be `/var/www/onebody/public`.

    Next you need to add these two lines to the config: `XSendFile On` and `XSendFilePath /var/www/onebody/public/system`. So, to recap, you need to have the following three lines in your Apache vhost:

        DocumentRoot /var/www/onebody/public
        XSendFile On
        XSendFilePath /var/www/onebody/public/system

15. Now enable the xsendfile Apache module: `sudo a2enmod xsendfile` and restart Apache: `sudo service apache2 restart`.

    Now, if you did all that right, you probably have OneBody running on your host. You will want to map a domain to your host with DNS, but to test it out, type `http://YOUR_IP_HERE` into a browser. If nothing comes up, you'll need to troubleshoot a few things (not in the scope of this document), such as firewall (iptables), is that the right _public_ IP address, etc. God be with you!

    Oh, and a few more things:

16. Follow the steps in [PostfixEmailSetup](http://github.com/churchio/onebody/wiki/PostfixEmailSetup) (your own server, moderate difficulty) or [MailgunEmailSetup](https://github.com/churchio/onebody/wiki/MailgunEmailSetup) (commercial service, easier setup) on the wiki for help with setting up incoming and outgoing email. (OneBody isn't half as good without this working, so this is a must.)

17. `RAILS_ENV=production whenever -w` to write the user crontab.

    This is necessary for a whole lot of things (you can see what it wrote by typing `crontab -e`) such as incoming email, printed directory job, group membership updates, etc.

18. Get an SSL certificate and:

    1. Setup Apache to only serve OneBody on SSL port 443.
    2. Redirect non-SSL traffic to the secure site.

Whew! We know that was a lot. If you made it this far, and OneBody is running, then congratulations!

What's next? Complete the form on the initial Setup screen, then head over to the Settings page in the Admin dashboard, and start customizing!

### Troubleshooting

**I only see a directory listing when I visit my site.**

Passenger isn't installed properly. Go back to steps 12 and 13 and try again. You might need to consult the Passenger install docs for further help.

**I cannot upload photos.**

You need to create the `public/system`, `tmp` and `log` directories and make sure they are writable:

    cd /var/www/onebody
    mkdir tmp log public/system
    sudo chmod -R 777 tmp log public/system

Also ensure that ImageMagick is installed:

    sudo apt-get install imagemagick


## Deploy with Capistrano

If you're familiar with Capistrano deployments, you can probably make use of the existing `config/deploy.rb` along with your own `config/deploy/production.rb` that includes your server name and custom config.

If you've never heard of Capistrano and/or you don't love thinking about spending your precious time automating server stuff, then you should probably go back up to the previous section for the manual install instructions. :-)