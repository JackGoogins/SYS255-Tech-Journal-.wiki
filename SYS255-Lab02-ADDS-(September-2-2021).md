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
1- Adding a DNS Record:
   - Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu
   - go to Forward Lookup Zone - yourname.local
   - Find and expand the forward lookup zone for your new domain
   - From the DNS Manager, select New Host (A or AAAA name): fw01-john
   - Add a reference to fw01, go ahead and check "Create associated (PTR) record"
   - Click ok if warning appears
2- Reverse DNS
   - Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as 
    shown below. Use the defaults, and add a Network ID for 10.0.5.
   - Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box and 
     re-applying fw01's properties. You should now be able to see 10.0.5.2 and 10.0.5.5 under the reverse lookup folder
         - You may need to click the refresh button (top left, third section file with green arrow circle)
 
### Creating Domain Users on ad01
1- create a named domain administrator account as well as a named non-privileged user account by 
    - On AD01, find the Active Directory Users and Computers option.
    - Under the Domain's user folder, add a new User.
    - Name first user you are creating as first.lastname-adm will be a Domain Administrator (privilege) and will have a distinct suffix (ADM) to show 
      this 
        - i.e Full Name: John Googins (adm)
    - Uncheck user must change password at next login
    - Add this user to the Domain Admins Group (right click user, add to group, under enter object name type Domain Admin)
    - Repeat these steps for the non privilege user (skip group add and do not put adm anywhere when naming user)

### Preparing wks01 to Join yourname.local

### Notes/Terms
<pre>
  - DNS Error: Because the environment was given an a .local top level domain(TLD), an error is indicated during installation. Valid top level domains 
    are domains like .com, .gov, .edu, .net. But because this is an internal domain, we will leave it as is. 
  - Installation and promotion process can sometimes be lengthy, working on the tech journal is an efficient way to kill time while you wait.
  -  Make sure that the Administrator password you provide for ad01's local administrator is a strong password, and that you remember it, otherwise you 
     will need to change it later or do a reinstallation.  This password will end up being the Domain Administrator's password
  - DNS: After installation and a lengthy reboot, the ad01 server's network configuration has changed somewhat.  The DNS server now points to 127.0.0.1 
    (which is the local loopback adapter for ad01), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS 
    Server.
      - (in terms of adding a DNS record) The following commands run from ad01 (ping fw01-john.googins vs IP address) show that we cannot access fw01 by 
         name and only by IP address. We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) 
         can resolve the domain name fw01.yourname.local to 10.0.5.2.
  - When your host is added, the capability to resolve a host by its hostname is enabled.  The reverse is not true.  We cannot get a hostname by IP 
    address until we create a reverse lookup zone.
  - Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server. 


</pre>
 
