OneBody has a handful of tasks that run on a scheduled basis. We use plain ol' crontab.

First, do some [[Email Setup]].

We use the [whenever](https://github.com/javan/whenever) gem to manage the crontab file. To update your crontab, just run:

```
cd /var/www/onebody
RAILS_ENV=production bundle exec whenever -w
```

See the [[Manual Installation]] page for some context.