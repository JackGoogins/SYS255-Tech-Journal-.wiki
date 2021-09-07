**vimtutor cmd
### SSH from Wks01 to dhcp01
   - Download putty onto workstation
   - When opened, type dhcp01-john into Hostname (port 22) and into Saved Sessions.
   - Log in as your use for your Linux DHCP workstation and run the command "sudo yum install dhcp" 
   - You will be required to re-enter your password. Once installation is complete, select yes {Y} when asked "is this okay?"

### Configuring DHCP Services 
  - Become the system user for a brief period of time using the command "sudo -i"
  - Open the dhcp configuration file using the vi or nano text editor
  - Type the command "sudo -i" and re-enter your password when prompted to
  - Type the command "vi /etc/dhcp/dhcp.conf"
  - Enter the command (under the comments): 
<pre>
subnet 10.0.5.0 subnet mask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "john-local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.100 10.0.5.150; 
}
</pre>
  - When done, press escape and type ":wq" (wq saves and quits file)



### Notes
  - Whenever you change or create a service configuration file, you generally need to start or restart the service involved... The systemd control 
    program systemctl is how you start, stop and status services.  



