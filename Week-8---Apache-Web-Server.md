### How to install Apache on mail01
* Update the local Apache httpd package by typing the command sudo yum update httpd 
* Install Apache by typing the command sudo yum install httpd 
* type sudo firewall-cmd --permanent --add-service=http 
    * This allows port 80 to open so Apache can server HTTP
* type sudo firewall-cmd --permanent --add-service=https
    * This allows port 443 to be enables so Apache can serve content over HTTPS as well
* Reload your firewall using the command sudo-firewall --reload


### Checking the Webserver
* Type sudo systemctl start httpd to boot up Apache (CentOS does not do this automatically)
* Check that the services are running by typing the command sudo systemctl status httpd
* Type hostname -I to see your host's IP Address
    * You can also type curl -4 icanhazip.com to see your public IPv4 from another location from the internet.
* Open wks02 and type http://10.0.5.4 (or your IP address)

### Setting Up Virtual Hosts
* Create an html directory for your domain (10.0.5.4) by typing sudo mkdir /var/www/10.0.5.4/html
    * -p = creates any necessary parent directories
* Create an additional directory to store log files for the site by typing sudo mkdir /var/www/10.0.5.4/log




### Important Commands 
<pre>
1- sudo systemctl stop httpd 
     - stops web server

2- sudo systemctl start httpd 
     - starts web server

3- sudo systemctl reload httpd 
     - for if you make a configuration change, use this to reload without dropping connections

4- sudo systemctl disable httpd
    - Apache is configured to start up automatically when the server is booted up. To stop that, use this command.

5- sudo systemctl enable httpd
    - re-enables services
</pre>
