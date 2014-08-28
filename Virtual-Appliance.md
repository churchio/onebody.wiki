**EXPERIMENTAL**

1. Download and install [VirtualBox](https://www.virtualbox.org/) or some other hypervisor technology that supports [Open Virtualization Format (OVF)](http://en.wikipedia.org/wiki/Open_Virtualization_Format).

2. Download the OVF and VMDK files (note: fix this)

3. Import the appliance.

      ![](http://church.io/docs/img/ovf_step1.png)

      ![](http://church.io/docs/img/ovf_step2.png)

      ![](http://church.io/docs/img/ovf_step3.png)

4. Once the machine is imported, right-click and choose *settings*.

      ![](http://church.io/docs/img/ovf_step4.png)

5. Click the *Network* tab and then choose *advanced*.

      ![](http://church.io/docs/img/ovf_step5.png)

      ![](http://church.io/docs/img/ovf_step6.png)

6. Click *Port Forwarding*

      ![](http://church.io/docs/img/ovf_step7.png)

7. Forward port 8080 from your local machine to the VM, as shown here:

      ![](http://church.io/docs/img/ovf_step8.png)

8. Save the settings and start the VM.

9. Once the VM is booted up, you can visit the website at http://localhost:8080.