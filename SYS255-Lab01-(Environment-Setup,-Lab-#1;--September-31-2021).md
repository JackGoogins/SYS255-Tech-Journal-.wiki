### Setting up a firewall (fw01):
<pre>
     *Ensure you have "cabled" your adapters (NA1: WAN, NA2: LAN)
1- Assign Interfaces
     - Double check MAC addresses 
     - Do not configure VLANs now
     - The WAN interface name should be changed to em0
     - LAN interface name should be changed to em1
     - If prompted for an optional interface, just select <ENTER>
2a- Setting IP address (For WAN):
     -  Select 2 to Set interface IP Address
     - Select 1 again to pick the WAN interface
     - Do not use DHCP for the WAN IPv4 address
     - Ensure you are using a 24 bit subnet mask
     - upstream gateway is 10.0.17.2
         * Use the gateway as your IPv4 name server as well
     - Do not use IPv6 (respond no when asked about DHCP)
     - Press <ENTER> to bypass IPv6 configuration
     - HTTP for the GUI, respond no (we want to use secure https)
2b - Setting IP address (For LAN):
     - Select 2 again to configure the other Interface's IP Address
     - Select 2 to pick the LAN interface
     - We are not using DHCP
     - Your LAN IP Address is 10.0.5.2 (same for every student)
     - Ensure are using a 24 bit subnet mask
     - No upstream LAN gateway (you are the gateway for the LAN).  
     - Press <ENTER> (No DHCP)
     - Press <ENTER> to bypass IPv6 configuration
     - Do not enable a LAN DHCP Server
     - Do not revert to HTTP
</pre>

### Setting Up Workstation (Windows 10):
<pre>
1a- Renaming a workstation
     - Open File Explorer
     - Right-click on “This PC”
     - Click “Properties”
     - Click on “Change Settings”
     - Click “Change” next to “To rename this computer…”
     - Type: wks01-yourfirstname
     - Check “firstname” to your real first name
          *Check to see name displayed on CMD prompt (type cmd in search bar at bottom of screen)
1b- Ensure the following network configuration items taken care of following installation:
     - go to IPv4 Properties:
        - right click bottom right corner to open network/internet settings, change adapter options, select ethernet and properties.
             **May require you to sign in as admin.
        - type in IP address, subnet mask, default gateway, and choose your preferred DNS server. 
</pre>

### GUI Configuration (for FW01)
<pre>
1- Navigate to fw01's IP LAN IP address (bypass any certificate warning).
2- Sign into pfsense (password on canvas in passwords tab)
3- Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN. Change the following to default:
     - System Wizard: General Information
        - Hostname: fw1-yourfirstname
        - Domain: yourfirstname.local
        - Primary DNS: 8.8.8.8
     - System Wizard:  Configure WAN Interface
        - RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
     - System / User Manager:  Set Root Password (not required, but if set, remember it)
</pre>

### Notes
<pre>
    - Always use PowerShell unless told otherwise by instructor
    - Remember passwords you set or you will have to go back and repeat your installation. 
    - All passwords needed for labs can be found on the canvas section of passwords (unless created by yourself)
   
</pre>

### Terms/Commanrds:
<pre>
    - Option 8 (fw01): works similar to the command "ping" on CMD prompt
    - Ping: tests reachability of one host to another
    - ping -n 1: sends ping out with a max of one line/packet
    - ping -h 3: cuts down ping result to go in a max. of three lines/packets
    - whoami/hostname: command that tells you your host name and workstation name
</pre>
