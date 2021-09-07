linux commands go here...
### Logging in (for the first time)
  - username(Default): root
  - password(Default): Ch@mpl@1n!21

### Configuring the Network for dhcp01: 
  - type nmtui into the command line.
  - Under ethernet, select edit. 
  - Change IPv4 to manual and enter the address, gateway, and DNS server;
       - IP Address and Netmask: 10.0.5.3/24
       - Gateway: 10.0.5.2
       - DNS: 10.0.5.5
       - Search Domain: yourname.local
       - Hostname: dhcp01-yourname (go to "set system hostname")
  - Once changes have been made, type systemctl restart network.
  - After restart, type exit.

### Adding a Privileged User:
  - Log in as root again using the previous credentials.
  - Once in, type useradd jgoogins. Then create a password
       - ### Alternate option: 
          - step 1 useradd -mk /etc/skel -s /bin/bash -d /home/username username
          - step 2 useradd -mk /etc/skel -s /bin/bash -d /home/ddunston -G wheel ddunston 
          - step 3 passwd username
 
  - 


 