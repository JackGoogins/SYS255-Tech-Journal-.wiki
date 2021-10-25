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
* Open wks02 and type http://web01.john.local

### Editing the Web file
* Type cd /var/www/html
* Type ls
* Type vi index.html
* Edit the file so it states the following:
<pre>

<html>
<head>
<title>My Local webserver</title>
</head>

<body>

<h1>My Local web server</h1>

</body>
</html>
<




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
