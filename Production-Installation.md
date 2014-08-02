**This page may be deprecated.  See [[Installation]]**

1. Install Ruby 2.1.1 or higher.
2. Install MySQL.
3. `cd /var/www && git clone git://github.com/churchio/onebody.git && cd onebody`
4. `mysql -u root -e "create database onebody; grant all on onebody.* to onebody@localhost identified by 'onebody';"`
5. `cp config/database.yml{.example,}`
6. `bundle install`
7. `cp config/secrets.yml{.example,} && vim config/secrets.yml` - add a random secret token (you can use `rake secret` to generate a new random secret)
8. `RAILS_ENV=production rake db:migrate`

TODO:

9. Install Apache + Passenger and point to `/var/www/onebody/public`.

RELATED PAGES:

[[CrontabSetup]]

[[EmailSetup]]

[[MailgunEmailSetup]]

[[PostfixEmailSetup]]