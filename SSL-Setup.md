TODO: improve this page.

1. Get an SSL certificate.

2. Setup Apache to only serve OneBody on SSL port 443.

3. Redirect non-SSL traffic to the secure site.

4. Set OneBody to use the SSL URL:

   ```
   cd /var/www/onebody
   RAILS_ENV=production bundle exec rails console
   Setting.set_global('Features', 'SSL', true)
   Site.current.save
   ```

5. Restart Apache.

If using Digital Ocean then this is simple, fast and free:  
https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-14-04

