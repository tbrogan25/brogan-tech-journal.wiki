# Week 11 Notes

## DNS and Addressing Slides

###  Domain Name System (DNS) Process
* The naming structure is comprised of a distributed, hierarchical system of servers
  #### Root DNS Servers
    * Top of the hierarchy
    * 13 named authorities
  #### Top-level-domain (TLD) Servers
    * Responsible for domains like .com, .org, .edu, etc.
  #### Authoritative Servers
    * Actually provide the answer for a query about a specific domain's host
    * Contains records for the domains they're responsible for
    * Ex: IP addresses for google.com hosts can be retrieved by google.com's authoritative name servers

### DNS Resolution Techniques
* Iterative:
  * The server responds with the name of another server to help find your information
* Recursive: 
  * The server sends the requests to the other servers to find the necessary records then returns them to the client
  * Vulnerable to DOS attacks, meaning DNS responses can be sent to a genuine IP after a spoofed IP requests the information

### DNS TTL
* DNS servers have caches for commonly-queried addresses and names
* DNS records expire which is determined by a TTL record

### DNS Protocol
* UDP port 53 as the server port

## VLAN Slides

### VLANs
* A group of devices on one or more LANs that are configured to communicate as if they were on the same physical LAN
* When actually, they're on physically different LAN segments

### VLAN Details
* Traffic cannot pass directly to another VLAN without a router
  * View them as subnets
* VLAN IDs are used to identify distinct VLANs throughout switches and routers
* Access port:
  * Port for end-devices and of which can only be assigned to one device
* Trunk port:
  * Port that can carry traffic for multiple VLANs, interconnecting switches
  * Tag the packets with the VLAN ID to keep track


