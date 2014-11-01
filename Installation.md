We currently have several different ways to install OneBody. Choose your own path:

|Method|Difficulty|Time Needed|Pros|Cons|
|------|----------|-----------|----|----|
|[DigitalOcean (automated)](http://installer.71m.us/install?url=https%3A%2F%2Fgithub.com%2Fchurchio%2Fonebody)|Easy|~ 10mins|Fast, two clicks|Less control over file locations|
|[[Docker|Installation with Docker]]|Moderate|~ 10mins|Fast, minimal typing|Difficult to debug without previous Docker experience|
|[[Manual|Manual Installation]]|Advanced|~ 1hr|Full control|Lots of typing, waiting, and possibly Googling errors|
|[[Capistrano|Deployment with Capistrano]]|Advanced|~ 30mins|Automate your deployment and future upgrades|Must have experience with Capistrano|

If you're not sure which way to go, or if you have any trouble, [jump in IRC](https://webchat.freenode.net/?channels=#church.io) and ask for help!

## Other, More Experimental Methods

|Method|Difficulty|Time Needed|Pros|Cons|
|------|----------|-----------|----|----|
|[[Amazon AMI]]|Easy|~ 5mins|Leverage Amazon's infrastructure|?|
|[[OVF (VirtualBox/VMWare)|Virtual Appliance]]|Easy|~ 2mins*|Zero typing!|Huge (1GB) file that can take about 15mins to download over a 10Mbps connection|

*not counting the time to download the file