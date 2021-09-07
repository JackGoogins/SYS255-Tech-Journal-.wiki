### SSH from Wks01 to dhcp01
   - Download putty onto workstation
   - When opened, type dhcp01-john into Hostname (port 22) and into Saved Sessions.
   - Log in as your use for your Linux DHCP workstation and run the command "sudo yum install dhcp" 
   - You will be required to re-enter your password. Once installation is complete, select yes {Y} when asked "is this okay?"

### Configuring DHCP Services 
  - Become the system user for a brief period of time using the command "sudo -i"
  - Open the dhcp configuration file using the vi or nano text editor

