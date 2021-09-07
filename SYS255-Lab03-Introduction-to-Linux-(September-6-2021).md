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
  - Type sudo -i to get admin privileges (will require you to re-enter password) 
       - ### Alternate option: 
          - step 1 useradd -mk /etc/skel -s /bin/bash -d /home/username username
          - step 2 useradd -mk /etc/skel -s /bin/bash -d /home/ddunston -G wheel ddunston 
          - step 3 passwd username
 
  - 


### Terms/Commands
<pre>
useradd: Program to add new users
-mk /etc/skel: Copy the contents of the directory /etc/skel to the new user's home directory.
-s /bin/bash:  The shell for the user.  The “shell” is equivalent to “cmd.exe” on Windows.
-d /home/ddunston: The home directory to create for the user.
-G wheel:  Add the user ddunston to the group “wheel” during account creation. By default, on CentOS, a user in the “wheel” group is a local admin because they have privileges to use sudo.
ddunston: The username for the new account.
</pre>


 