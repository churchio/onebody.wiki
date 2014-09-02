This might not be the absolute best way to backup, but it is fairly fool-proof.

If you installed with Docker, then:

```
mysqldump -uroot -pyourpassword onebody > /var/data/onebody/files/onebody.sql
tar czvf ~/onebody_backup_`date +%Y-%m-%d-%H%M`.tgz /var/data/onebody/files
```

Otherwise:

```
mysqldump -uroot -pyourpassword onebody > /var/www/onebody/db/onebody.sql
tar czvf ~/onebody_backup_`date +%Y-%m-%d-%H%M`.tgz /var/www/onebody/db/onebody.sql /var/www/onebody/public/system
```

## Restore

To do a restore of the SQL database, extract the tgz file, then:

```
mysql -uroot -pyourpassword onebody < onebody.sql
```

In the off chance that the photo files and attachments were lost, you also have a copy of them in your backup. Just copy them back to `/var/www/onebody/public/system`.