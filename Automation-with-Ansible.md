# Automation with Ansible

## Summary

In this lab, I

## Controller on Ubuntu 22.04
Edit /etc/netplan/00-installer-config.yaml 
```
network:
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 10.0.5.90/24
      nameservers:
        search: [timothy.local]
        addresses: [10.0.5.5]
      routes:
        - to: default
          via: 10.0.5.2  
```

![image](https://user-images.githubusercontent.com/89802481/221245479-4899e7f1-57e9-4aa5-9dcf-d06892a61fc1.png)


Edit /etc/hosts
[IP address] [FQDN] [hostname]

![image](https://user-images.githubusercontent.com/89802481/221245316-265300ce-a418-4e69-ab1b-34f64e8b2d85.png)


Edit /etc/hostname
[hostname]

![image](https://user-images.githubusercontent.com/89802481/221245384-b86ab59d-0f25-420a-98cf-69c0c0165fbd.png)

Ubuntu has sudo group

Edit /etc/resolv.conf
search timothy.local

![image](https://user-images.githubusercontent.com/89802481/221246157-30163a6f-7e9d-4cdc-915a-0186cb0ebc93.png)

https://galaxy.ansible.com/bertvv/httpd
https://www.ssh.com/academy/ssh/copy-id
https://unix.stackexchange.com/questions/371264/proper-dns-suffix-setup-ubuntu-17-04
https://www.how2shout.com/linux/how-to-set-dns-nameserver-on-ubuntu-22-04-lts-jammy/
https://gridscale.io/en/community/tutorials/hostname-fqdn-ubuntu/
https://www.saotn.org/manually-install-openssh-in-windows-server/