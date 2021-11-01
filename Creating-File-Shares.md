### Configuring fs01 network settings
* Reset your password as prompted to when you boot up the server
* Type sconfig to edit your network settings by selecting option 8:
   * IP address: 10.0.5.10
   * Default Gateway: 10.0.5.2
   * Preferred DNS Server: 10.0.5.5 (option 2)
* Select option 4 to return to the main menu.
* Select option 1 to join the domain (will require you to sign in as an authenticated user)
* Rename your hostname to fs01-yourname
* Restart your workstation so the changes you made are applied 

### Configuring the File Server (ad01)
* Go to Server Manager
* Add server (fs01) and select  "Enable access-based enumeration". 
* Under "Server Roles", select "File Server Resource Manager" and install your changes.



 