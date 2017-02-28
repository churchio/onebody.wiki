# Introduction

Your installed site is not secure by default.  You must obtain and install an SSL security certificate that is provided by a certificate authority.  Let's Encrypt is a freely available certificate authority provided by the Electronic Frontier Foundation, who provides and supports tools to automate the process of obtaining and renewing your certificate.  [This LE Getting Started](https://letsencrypt.org/getting-started/) article explains the basics of how it works.  The instructions below give you information on completing this install for yourself.

# For DigitalOcean Installs

_NOTE: As of this writing, the best way to add SSL to an install using the DigitalOcean automation was to compile and run the latest version of the Certbot client as opposed to the current "released" version.  This documentation should be updated once the released version includes this functionality._

## Prerequisites
1. You have completed the DigitalOcean push button install and verified the site is running.
2. You own a domain name for the site and have set up DNS to resolve to the site's IP address, and you've proven this is working.
3. You have been able to use SSH to access a console to the server so you can run commands.

## Process

1. Open a console on the server (virtual console through the DO control panel might work, but is not recommended).

2. Edit your vhost to include your domain name by editing the file: `/etc/nginx/sites-available/onebody` to make it look like this (substituting `www.example.com` with your domain name):

        server {

            listen 80;

            client_max_body_size 25m;

            server_name www.example.com;

            ...

3. Follow the instructions on [this article](https://certbot.eff.org/docs/contributing.html#running-a-local-copy-of-the-client) to run a local copy of the certbot client.  You will end up entering commands similar to these:

   ```
     cd ~
     git clone https://github.com/certbot/certbot
     cd certbot
     ./letsencrypt-auto-source/letsencrypt-auto --os-packages-only
     ./tools/venv.sh
     source ./venv/bin/activate
     certbot --nginx
   ```

If this all completed successfully, you should see messages at the end that suggest how to test your site to make sure it's working; you should also be able to go to your site at `https://www.yourdomain.com` and see OneBody come up.

# For All Other Installs

1. Get and install an SSL certificate:

   * [Instructions for Nginx](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04)
   * [Instructions for Apache](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-14-04)

2. Setup Apache/Nginx to only serve OneBody on SSL port 443.

3. Redirect non-SSL traffic to the secure site.

4. Set OneBody to use the SSL URL:

   ```
   cd /var/www/onebody
   RAILS_ENV=production bundle exec rails console
   Setting.set_global('Features', 'SSL', true)
   Site.current.save
   exit
   ```

   If you installed the deb package, getting a console is a bit different:

   ```
   onebody run rails console
   Setting.set_global('Features', 'SSL', true)
   Site.current.save
   exit
   ```

5. Restart Apache/Nginx.