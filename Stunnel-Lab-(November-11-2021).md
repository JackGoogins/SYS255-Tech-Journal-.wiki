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

