### What is stunnel?
Stunnel is a program that works with others to provide TLS encryption without the need to completely reconfigure a system. It works by using TCP wrappers which wrap TCP traffic with encryption to make it more secure. 

### Requirements before you start:
Networked and functional web01
Working apache website 
Networked and functional mail server

### Installation and Configuration of HTTPS:
* First, install stunnel: sudo yum -y install stunnel
* Go to the configuration file (cd /etc/stunnel -> ls -> sudo vi stunnel.conf)
* Press "i" to insert the following code: 
<pre>
[https]
accept = 443 
connect = 127.0.0.1:80
cert = /etc/stunnel/stunnel.pem
</pre>
* Create a key by using the commands:
<pre>
sudo openssl genrsa -out key.pem 2048
</pre>
* Then, use the key to create the certificate:
<pre>
sudo openssl req -new -x509 -key key.pem -out cert.pem -days 1095
</pre>
* When prompted to, enter the information below:
   * Country Name: US
   * State: Vermont
   * Locality Name: Burlington 
   * Organization: Champlain College
   * Organizational Unit: ITS
   * Common Name (hostname): spiderman01.john.local
   * Email Address: []
* Type sudo -i to switch to a root user. Type cd /etc/stunnel to go to the directory.
* Type cat key.pem cert.pem >> /etc/stunnel/stunnel.pem to move the key and certificate to the stunnel directory. 
* Type exit to leave root user.
* Repeat these steps for SMTP (change port to :127.0.0.1:80 and accept 588)

### Testing stunnel:
* Type the command sudo stunnel stunnel.conf 
* On a workstation, navigate to your website: https://spiderman01.john.local
    * Be sure to type https, not http.



