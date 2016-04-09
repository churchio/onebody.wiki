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