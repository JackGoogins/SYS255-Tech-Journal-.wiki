### Find and edit the virtual machine properties for ad01 by adjusting the network adapter:
<pre>
1- go to settings on vcenter01 and switch network adaptor #1 to your LAN server (LAN-john.googins)
2- boot up the VM and launch web console
</pre>

### Configurations 
<pre>
1- Set admin. password (do product key later)
2- For host and network connections:
   - Find and run Server Manager on desktop
   - Select local server manager 
   - Set the following:
        * IP Address:  10.0.5.5
        * Netmask: 255.255.255.0
        * Gateway 10.0.5.2 (Make sure fw01 is running).
        * DNS: 10.0.5.2
        * Discoverable option:(if dialog shown) select Yes for those systems on your LAN.
        * Time should be set to UTC-5:00 Eastern Time (US & Canada)
        * Computer name:  ad01-yourname
   - After renaming your computer, restart it. Then, check your local server manager to ensure that it worked (should show ethernet address, your 
     computer name, remote management is disabled and both remote desktop and NIC teaming are enabled)  
</pre>

### Checking the Network
<pre>
Using a command or PowerShell prompt, double check that your hostname by using the command "whoami" and ping google as well to make sure you can reach Google's host. 
</pre>