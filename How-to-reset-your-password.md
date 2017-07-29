If you cannot log in as an administrator because you've forgotten your password, ssh into your server and run these commands:

```
onebody run rails console
p = Person.find_by(email: 'tim@timmorgan.org')
p.password = 'password'
p.save!
exit
```

You should now be able to log in using that password!