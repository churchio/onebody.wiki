We recommend serving OneBody with Apache, but only because that's what we know and are willing to lend help with. 😜

One thing we do know is you should tell Rails to use a different Sendfile header, by setting the environment variable `SENDFILE_HEADER`, which we think you can do in your nginx config like this:

```
env SENDFILE_HEADER=X-Accel-Redirect
```

This setting is available as of OneBody 3.4.0 and later.

Good luck!