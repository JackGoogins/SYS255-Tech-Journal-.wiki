### Find and edit the virtual machine properties for ad01 by adjusting the network adapter:
1- go to settings on vcenter01 and switch network adaptor #1 to your LAN server (LAN-john.googins)
2- boot up the VM and launch web console

### Configurations 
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

### Checking the Network

Using a command or PowerShell prompt, double check that your hostname by using the command "whoami" and ping google as well to make sure you can reach Google's host. 

### Installing the ADDs Role
1- Open Server Manager
2- Go to the Manage menu and select Add Roles and Features
3- Select Active Directory Domain Services --> add features --> Active Directory Domain Services 
4- Choose the restart destination server option and select yes on the confirmation dialog

### Promotion 
1- after installation, click link to promote the server.
2- Create a new forest, name it firstname.local
3- Click next and enter a DSRM password
   - Installation will take a few minutes and a reboot.  When you log back in, you will be logging in as the Domain Administrator (with credentials in 
     Active Directory) as opposed to the Local Administrator (credentials stored locally & not in an AD domain).

### DNS
 
