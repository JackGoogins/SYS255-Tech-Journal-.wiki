### How to Install Realmd on your mail01 server. 
* Once logged in, go to a root user by typing sudo -i
* Type the command: 

<pre>
yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python
</pre>

* Update the /etc/hosts file and /etc/resolv.conf so that dns name or hostname of AD server gets resolved correctly:

<pre>
seach web01-john
nameserver 10.0.5.5
</pre>

* Type vi /etc/sssd/sssd.conf and edit so it looks like the following:

<pre>
use_fully_qualified_names = False
fallback_homedir = /home/%u
</pre>

* Reset the sssd services by typing systemctl restart sssd and systemctl daemon-reload
* Type realm join --user=john john.local
* To verify you have joined the domain, type realm list and your output should look like this:
<pre>
realm list
example.com
  type: kerberos
  realm-name: JOHN.LOCAL
  domain-name: john.local
  configured: kerberos-member
  server-software: active-directory
  client-software: sssd
  required-package: oddjob
  required-package: oddjob-mkhomedir
  required-package: sssd
  required-package: adcli
  required-package: samba-common-tools
  login-formats: %U
  login-policy: allow-realm-logins
</pre>

*Go to a workstation that has Putty installed on it. 
*Open Putty and type "web01" and then login as a domain user. 
