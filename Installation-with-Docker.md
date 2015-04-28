Operating System: Linux (Ubuntu recommended)

This installation technique uses the Linux container technology [Docker](https://www.docker.com/).

**I do not recommend this install technique unless you are willing to learn how to use Docker and [read the docs](https://docs.docker.com/userguide/).** 

There is a video screencast of this process [here](https://www.youtube.com/watch?v=Qk2lKArhlyE).

1. Get a dedicated server or Virtual Private Server (VPS) running 64-bit Ubuntu Linux and install Docker on it. Make sure it has at least **1 GB of RAM** (I haven't seen 512 MB option work yet, though it may be possible).

    The absolute easiest and quickest is to sign up at [DigitalOcean](https://www.digitalocean.com/?refcode=10392bfe8401) (FYI that link contains Tim's referral code) and use their one-click Docker install option.

2. `ssh root@IP_OF_YOUR_HOST`, then type this:

        apt-get install -y ruby
        git clone git://github.com/churchio/onebody.git && cd onebody
        # note, the 3.4.0 release has a problem and Docker can't build it -- use 'master' for now
        git checkout master
        git pull
        script/docker/bootstrap

    Next, run `rake db:seed`, like this:

        docker run -t -i --rm --link onebody-data:db -v /var/data/onebody/files:/data onebody rake db:seed

    That last command wouldn't normally be needed, but we forgot to include it in the 3.4.0 release. :(

    The bootstrap command does roughly the following (in case you want/need to run the commands yourself):

        apt-get install pwgen
        cp config/database.yml{.docker-example,}
        sed "s/SOMETHING_RANDOM_HERE/$(pwgen -s -1 100)/" config/secrets.yml.example > config/secrets.yml
        docker run -d --name="onebody-data" -p 127.0.0.1:3306:3306 -v /var/data/onebody/db:/data -e USER="onebody" -e PASS="$(pwgen -s -1 16)" paintedfox/mariadb
        docker build -t onebody .
        docker run -t -i --rm --link onebody-data:db onebody bundle exec rake db:create db:migrate db:seed
        docker run --name="server" -d --link onebody-data:db -v /var/data/onebody/files:/data -p 80:3000 onebody /server
        docker run --name="worker" -d --link onebody-data:db -v /var/data/onebody/files:/data onebody /worker -c -e production

3. Now visit your site at `http://IP_OF_YOUR_HOST` and set it up!

   Of course, it would be preferable to set up DNS for your host so you can have a nice address.

4. Set up email, using our [MailgunEmailSetup](https://github.com/churchio/onebody/wiki/MailgunEmailSetup) instructions. This is important for incoming and outgoing email to work. Also, since signing up with the system sends an email, sign-up will fail for new users until this is complete.

## Restart Issues

Docker 1.1.1 isn't restarting the containers on boot of the host machine due to a bug :-(

To start them back up:

```
docker start onebody-data
docker start server
docker start worker
```

This should be fixed once Digital Ocean upgrades to Docker 1.1.2.

## Accessing Logs

To see your Rails logs:

```
cd /var/data/onebody/files/log
tail -f production.log
```

This will let you "tail" the log. If you're encountering an "Oops, something went wrong" error on the site, this is the best way to get some insight into what went wrong.

## Backing Up

All the data is stored in `/var/data/onebody`. Backing up that folder should be sufficient, though a real database dump to SQL would be a bit safer. For that:

```
docker run --rm -i -t --link onebody-data:db -v /var/data/onebody/files:/data onebody bash
> mysqldump -h "$DB_PORT_3306_TCP_ADDR" -u "$DB_ENV_USER" -p "$DB_ENV_PASS" onebody > /data/onebody.sql
> exit
```

## Troubleshooting

**When I try to generate a printed directory, I never receive it.**

First, check that the "worker" container is running:

```
docker ps
```

If you don't see a container with the name "worker", then start it:

```
docker start worker
```

Then check again that it is running.

Also, make sure you have [[Email set up|MailgunEmailSetup]], as the printed directory must be emailed to you.

Last, check the log at `/var/data/onebody/files/log/production.log` to see if there are any error messages.

**I changed a file in the `onebody` directory but it's not taking effect on the site.**

That is because the running Docker container and the Docker image still have old copies of the files. To update the image and the container, follow the instructions in step 3 of the next section.


## Upgrading OneBody

1. Back up your data in `/var/data/onebody` somewhere safe.

2. Get the latest code:

        cd onebody
        git fetch origin
        # note, the 3.4.0 release has a problem and Docker can't build it -- use 'master' for now
        git checkout master
        git pull

    Replace `NEW_VERSION_NUMBER` above with the latest version number from the [Releases page](https://github.com/churchio/onebody/releases).

3. Dispose of the old Docker containers and build new ones.

        docker stop server
        docker stop worker
        docker stop onebody-data
        docker build -t onebody .
        docker start onebody-data
        docker run -t -i --rm --link onebody-data:db onebody bundle exec rake db:migrate
        docker rm server
        docker run --name="server" -d --link onebody-data:db -v /var/data/onebody/files:/data -p 80:3000 onebody /server
        docker rm worker
        docker run --name="worker" -d --link onebody-data:db -v /var/data/onebody/files:/data onebody /worker -c -e production

4. Check to see if there are any [version-specific upgrade notes](https://github.com/churchio/onebody/wiki/Manual-Installation#version-specific-upgrade-information) and follow the steps.

    For commands that require rake, you can't just run those directly. You need to instead be in a temporary docker container, like this:

        docker run -t -i --rm --link onebody-data:db -v /var/data/onebody/files:/data onebody bash
        $ cd /var/www/onebody
        $ rake command goes here

## Getting a shell prompt "inside" the container

You can use [docker exec](https://docs.docker.com/reference/commandline/cli/#exec), or you can create a new, temporary container and get a bash prompt inside that. Since you have access to the same database and same shared files, it's virtually the same.

Here's how:

```
docker run -t -i --rm --link onebody-data:db -v /var/data/onebody/files:/data onebody bash
onebody@720ea80a0be5:~$ cd /var/www/onebody
onebody@720ea80a0be5:/var/www/onebody$ bundle exec rails console
irb(main):001:0> Person.first.email
=> "tim@timmorgan.org"
```