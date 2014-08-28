If you're familiar with [Capistrano](http://capistranorb.com) deployments, you can make use of the existing `config/deploy.rb` along with your own `config/deploy/production.rb` that includes your server name and custom config.

Once everything is setup, deploying new versions of OneBody to your server will be as simple as:

```
cap deploy
```

Capistrano will take care of pushing new code, migrating your database, compiling assets, etc.

If you've never heard of Capistrano and/or you don't love thinking about spending your precious time automating server stuff, then you should probably go back and pick a different installation method. :-)