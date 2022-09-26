# Week 5 Notes

## Intro to Subnetting Slides

### Subnet Masks
* Subnet masks determine which parts of an IP address are the network ID and host ID. 
  * Determines the network ID with 1s and the host ID with 0s
  * The network ID always comes first, meaning a subnet mask always starts with a certain amount of 1s
* All devices on a network must have the same network ID! AKA the subnet mask with bits set to 1

### Subnetting
* Networks may need to be divided into smaller networks, or subnets, due to broadcast storms from too many hosts
* Adding bits from the host section to the network section of the subnet mask allows more bits for subnets
  * This ultimately "changes" the network ID, making more networks (or subnets)
  * The subnet portion of the network ID can change while the original network ID cannot
  * The amount of subnets that can be created from the subnet network ID can be determined by solving 2^bits in the subnetwork ID
* Every bit that's added to the network ID portion of a subnet mask, the amount of useable hosts is cut in half
* Because of this, the desired subnetworks should be configured from most-amount-of-hosts to least

### Subnetting Example
* A university is assigned a network address of 153.10.0.0/16
* The university has four divisions that will need to be subnetted
  * Wireless Network: 1,600 users
  * Central Campus: 1,000 users
  * West Campus: 500 users
  * East Campus: 500 users
* Subnet for Wireless Network: 153.10.0.0/21
  * 153.10.0.1 - 153.10.7.254
* Subnet for Central Campus: 153.10.8.0/22
  * 153.10.8.1 - 153.10.11.254
* Subnet for West Campus: 153.10.12.0/23
  * 153.10.12.1 - 153.10.13.254 

