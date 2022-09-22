# DHCP
## Summary
In this lab, I installed and configured Linux DHCP services on dhcp01.timothy.local via a.........

## Installing PuTTY and DHCP services



## Configuring DHCP Services
- Exit vi via 'ESC' key then 'ZZ' command
- To edit again once viewing file with vi, use ['i'](https://www.computerhope.com/unix/uvi.htm#syntax) command for inserting

## TROUBLES
- Accidentally manually configured ad01 to have dynamic IP. Noticed as 10.0.5.101 (not .100, beginning of scope?)
- Tried using PuTTY to see changes but couldn't access. Then pinged but still didn't work via HOSTNAME.
- Something is wrong with DNS. Checked DNS records, all are fine.
- Realized ad01 was not pointing to its loopback address as a DNS server and thus could not access its own  records for other machines
- Now DHCP will not assign lowest IP in its scope because of those misconfigured machines
- Possible solution: wait for lease time to run out (12 hours), then attempt dhcp on wks01
https://greenwireit.com/linux/how-to-show-dhcpd-leases-on-centos-and-most-linux-distros/
- Uninstalled and WORKED!!