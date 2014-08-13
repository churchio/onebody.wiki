Welcome! This page covers items of concern for administrators setting up OneBody for the first time. In this wiki, we cover: 

* First Time Setup
* The Admin Dashboard

## First Time Setup
The first time you fire up OneBody, you'll be asked to configure your domain, and add an admin account. This account will be used to configure your administrative settings, which we'll cover in more detail below.

![First Time Setup](http://i.imgur.com/mc7qjK5.png)

Field | Description
------------ | -------------
Domain Name |  Enter your domain name, without any leading "http://www", like so: "example.com" or "members.mychurch.com"
Admin Account | Enter your admin account details and save. 

We'll be using these in the next few steps.

## The Admin Dashboard

![Admin Dashboard](http://i.imgur.com/acPgCiy.png)

The administrative settings page is where you can specify additional details about your OneBody installation. This area contains settings that are used to control your OneBody application, so tread with caution :).

* Select the _Settings_ button in the _Customization_ section to access the _Site Settings_.

### Name Tab

![Name Tab](http://i.imgur.com/KXsPtGu.png)

Field | Description
------------ | -------------
Host/Domain Name | See First Time Setup.
Community Name | Enter the name of your community. This is displayed at the top left of the screen and also on the sign-in page, and is used in the verification email.
Site | The name of the site. Displayed on the top right, next to the user dropdown. Also used in the verification email.

What's the difference between a site and a community?
TODO: OneBody can support multiple sites (known as multi-tenanting)..

### Contact Tab
![Contact Tab](http://i.imgur.com/mAPOAYV.png)

This tab allows you to specify contact details (both email and physical) that are used throughout your site. You can set these to all the same details or different ones, depending on separation of duties in your community.


#### Email Addresses
Field | Description
------------ | -------------
Send Email Changes To | Email address notified when email addresses are changed. No email will be sent if the field is blank.
Send Updates To | Email address notified when a person updates their profile
Birthday Verification Email | Enter the email address to be notified when someone requests verification via birthday. This field is required. TODO: Expand
Bug notification Email | Enter the email address that should receive OneBody bug reports. Typically, this would be the person responsible for technology in your church. TODO: Expand

For more information on the options for controlling profile and email address updates, see TODO: Link

#### Church/Community Contact Details.

Field | Description
------------ | -------------
Community Office Phone | Enter the telephone number members should contact for OneBody support. This is also displayed in the verification email.
Community Address | Enter the physical address of your community. This is viewable on the terms of use.
Community Email | Users will be directed here if they want general information about your community. TODO: Expand
Tech Support Email | Users will be directed to send an email here if they need technical help with the site. TODO: Expand
