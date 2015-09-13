Following are instructions for setting up a [Mailgun](http://www.mailgun.com) account for incoming and outgoing email with OneBody. Mailgun offers a free tier for up to 10,000 email messages per month.

## The Easy Way

(This works as of release 3.5.0 of OneBody.)

1. Ensure your domain is set correctly in Settings.
1. Sign up for Mailgun and verify your domain there. (Follow their help docs for guidance here.)
1. Visit http://yoursite.com/setup_email
1. Paste in your Mailgun api key.
1. Click the button to create a route.
1. (Optional) Visit Mailgun to see if the route was set up properly.

If you have any trouble with this, please read the section below to manually set up the catchall route.

## The Manual Way

*For the instructions below, we're going to assume your OneBody domain is members.mychurch.com. Just replace that with your own domain everywhere below.*

In the Mailgun web interface:

1. Create a domain. Make sure it matches exactly the domain you use for your OneBody website, e.g. if your OneBody site is members.mychurch.com, then your Mailgun email domain should also be members.mychurch.com. If you want to live dangerously, you can set it differently, but you'll need to [set your OneBody email_host](https://github.com/churchio/onebody/commit/6f531e1cd1301d1f26cab281de5402b71a97382f) to match.

1. After creating a domain in Mailgun go through the steps that mailgun provides in order to **Add Sending & Tracking DNS Records**. You can add all three types (TXT, CNAME, MX). 

1. Create a priority 0 "catchall" route in Mailgun (this is in the routes section of Mailgun) that forwards to `http://members.mychurch.com/emails.mime`. The final route should look like this:

        0 	catch_all() 	forward("http://members.mychurch.com/emails.mime")

1. Under the "Domain information" section, take note of your SMTP Login and Password information.

Finally, on your OneBody server:

1. Edit your `onebody/config/email.yml` file to look like this (replace `YOUR_SMTP_USERNAME` and `YOUR_SMTP_PASSWORD` below with the details you got in step 3 above; also remember to change the "members.mychurch.com" to your own domain name):

        development:
        test:
        production:
          smtp:
            address: "smtp.mailgun.org"
            domain: "members.mychurch.com"
            port: 587
            user_name: "YOUR_SMTP_USERNAME"
            password: "YOUR_SMTP_PASSWORD"

2. Restart your server.

    For Apache and Passenger, run `touch tmp/restart.txt`.

    For Docker:

        docker build -t onebody .
        docker stop server
        docker rm server
        docker run --name="server" -d --link onebody-data:db -v /var/data/onebody/files:/data -p 80:3000 onebody /server

3. Send email both ways (an incoming message from an outside address to a OneBody Group address; and an outgoing message from the website) to test that everything is working.

## Troubleshooting

* Use the Mailgun "Logs" tab to see if there are any error messages.
* Ensure your `config/email.yml` file is formatted properly. Indentation should use two spaces (no tabs).
* Make sure to restart your server for the changes to take effect.
* If you are using **digital ocean** make sure to not input your domain name when adding DNS records which is different from the instructions that mailgun provides. read this [article](http://code.krister.ee/mailgun-digitalocean/) for more detailed information on getting mailgun and digital ocean set up.
* **Digital Ocean** is [blocking the SMTP ports for new accounts](https://www.digitalocean.com/community/questions/smtp-impossible). If you are using them, make sure to open a support ticket in order to use Mailgun or any external email service. 