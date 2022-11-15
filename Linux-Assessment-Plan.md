## Pre-Config -- CentOS Linux
* Network/LAN
  * vCenter LAN
  * ```nmtui```
    * IP, netmask, gateway, DNS, domain, hostname
    * .10, /24, .2, .6, timothy.local, blog01-timothy
  * ```systemctl restart network```
* Admin User
  * ```useradd [username]```
  * ```passwd [username]``` 
  * ```usermod -aG wheel [username]```
* DNS records
* Domain join
  * ```sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd```
  * ```realm join --user=[your-domain-admin-username]@[yourdomain.local] [yourdomain.local]``` aka ```realm join --user=timothy-brogan-adm@timothy.local timothy.local```
  * ```realm list```  

## Config
* HTTP server
  * ```yum install httpd```
  * ```firewall-cmd --add-service=http --permanent```
  * ```firewall-cmd --add-service=https --permanent``` 
  * ```firewall-cmd --reload```
  * ```systemctl enable httpd```
  * ```systemctl start httpd```
* Content Management 
  * https://www.tecmint.com/install-mediawiki-on-centos-7/



## Credentials
* Localhost login:
  * root
  * Ch@mpl@1n!22
* New admin user:
  * timothy
  * t0wnHall!820

* SQL Root User:
  * root
  * Ch@mpl@1n!22

* SQL Database Name:
  * tims_wiki
  * User: tim@localhost
  * pass: password

* MediaWiki Admin name
  * timothy
  * t0wnHall!820
