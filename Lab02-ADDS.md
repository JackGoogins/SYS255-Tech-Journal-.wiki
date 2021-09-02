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



</pre>