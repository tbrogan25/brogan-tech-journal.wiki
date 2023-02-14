## Configuring HTTPS on Apache
### Prerequisites:
* Web server has a signed certificate from a CA
* Web server has a public key as well as a private key 

### Steps
1. On the web server:
   - Move the certificate to the ``/etc/pki/tls/certs`` directory
   - Move the private key to the ``/etc/pki/tls/private`` directory
2. Install ``mod-ssl`` with:
   - ``yum -y install mod_ssl``
3. Update ``/etc/httpd/conf.d/ssl.conf``
   - Add the certificate file path to the ``SSLCertificateFile`` field
   - Add the private key file path to the ``SSLCertificateKeyFile`` field
4. Update the firewall to include port 443
5. Restart httpd.service
6. Success



### Troubles

![image](https://user-images.githubusercontent.com/89802481/218832253-7116976f-6e3d-407e-ab2e-a3c9a3c706a5.png)

I had trouble starting httpd after the above steps. I eventually found success with the following [commands](https://unix.stackexchange.com/questions/377903/can-not-restart-the-httpd-service):
```
getenforce
setenforce 0
systemctl start httpd
```

According to the forum, this trouble occurred because SELinux (an advanced access control mechanism) was not allowing Apache to connect on port 443. I had to allow more permissive permissions.

![image](https://user-images.githubusercontent.com/89802481/218832765-839b9bcf-e935-44c9-a181-f002699046cd.png)
