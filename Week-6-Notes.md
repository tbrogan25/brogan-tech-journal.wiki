# Week 6 Notes

## Subnetting Pt. II Slides

### Determining Host Ranges
* Valid host IPs on a subnet:
  * Cannot contain all 0s
  * Cannot contain all 1s
* The amount of useable IPs can be found by subtracting 1 from the total possible amount
  * With a subnet mask of /24 (255 IPs in host ID), 254 IPs can be actually used for devices

### Subnetting Techniques
* When subnetting, the amount of different host IDs follow patterns depending on how many bits are in use by the network ID
  * /25 network addresses mean that the host increment is 127 before the subnet ID changes to a multiple of 128
  * For example, 192.168.1.0/25 with the 25th bit being the subnet ID means that the host ID will reach a maximum of 127 before the subnet ID increases to 128 (an increment of 128)
  * Subnet 1: 192.168.1.0
    * Range: 192.168.1.1 - 192.168.1.127
  * Subnet 2: 192.168.1.128
    * Range: 192.168.1.129 - 192.168.1.255

### Champlain Networks
* Champlain's network: 216.93.144.0/20
* Some of its subnets use other private network addresses made possible by NAT, which maps private IPs to public ones
