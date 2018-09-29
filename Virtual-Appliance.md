**NOTE: We assume you'll be installing our OVF in your existing virtualization infrastructure. If you don't have any, then this may not be what you're looking for...**

Instructions below give an example of how to install the OVF in VirtualBox, but your infrastructure may be completely different. YMMV.

1. Download and install [VirtualBox](https://www.virtualbox.org/) or some other hypervisor technology that supports [Open Virtualization Format (OVF)](http://en.wikipedia.org/wiki/Open_Virtualization_Format), such as VMWare Workstation or ESX. You can find a list of software that supports OVF [here](https://en.wikipedia.org/wiki/Open_Virtualization_Format#Industry_support).

    These instructions show how to import the OVF using VirtualBox. You should consult your software's documentation for instructions specific to you.

2. Download the latest zip file here: [downloads.church.io](https://downloads.church.io/onebody/virtual-appliance/). Unzip the file somewhere on your hard drive where the contents can be stored permanently.

3. Import the appliance by selecting the `onebody.ovf` file you just got from the zip file.

      ![](https://downloads.church.io/onebody/docs/ovf_step1.png?1)

      ![](https://downloads.church.io/onebody/docs/ovf_step2.png?2)

4. Once the machine is imported, right-click and choose *settings*.

      ![](https://downloads.church.io/onebody/docs/ovf_step3.png?3)

5. Click the *Network* tab and then choose *advanced*.

      ![](https://downloads.church.io/onebody/docs/ovf_step4.png?4)

6. Click *Port Forwarding*

      ![](https://downloads.church.io/onebody/docs/ovf_step5.png?5)

7. Forward port 8080 from your local machine to the VM, as shown here:

      ![](https://downloads.church.io/onebody/docs/ovf_step6.png?6)

8. Save the settings and start the VM.

9. Once the VM is booted up, you can visit the website at [http://localhost:8080](http://localhost:8080).

## Ports

You should forward the following ports from the outside world if you intend to use this in production:

|port|protocol     |
|----|-------------|
|80|http (Apache)|
|25|smtp (Postfix)|

## DNS

In production, you'll likely want a domain name people can remember :-) The following DNS entries should be added:

|type      |hostname      |destination|
|----------|--------------|-----------|
|`A` record|yourdomain.com|1.2.3.4|
|`MX` record|yourdomain.com|yourdomain.com|

## SSH (Warning)

The default user is:

    username: onebody
    password: onebody

You should definitely log in and change this password if you ever intend to expose SSH (port 22) to the outside world.

**WARNING:** If you intend to expose the SSH port to the Internet, you **MUST** [regenerate the server keys](http://www.cyberciti.biz/faq/howto-regenerate-openssh-host-keys/) first! If you don't, you will be hacked.

## Deploying in Production

You can help write this section! How are you using this appliance?

## Troubleshooting

If you get a black screen on boot in VirtualBox, here is how to fix it:

![](https://downloads.church.io/onebody/docs/disable_nested_paging.png)