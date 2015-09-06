OneBody provides a basic API for many operations, especially remote updating of people and family data.

## Authentication

Every call to the API requires http basic authentication:

* Username is the email address of a user with super admin privileges.
* Password is their API key

You can specify basic auth with [curl](http://en.wikipedia.org/wiki/CURL) with the switch `-u`, like so:

```
curl -u admin@example.com:APIKEYHERE http://onebody.yoursite.com/...
```

## Getting an API Key

To create an API key, you can use the Rails console:

```
bundle exec rails console
me = Person.where(email: 'your-email@example.com').first
me.api_key = SecureRandom.hex(25) # 50 hex digits
me.save!
```

[[Authentication API]]