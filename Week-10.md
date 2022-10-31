# Week 10 Notes

## Introduction to UDP Slides

### What's UDP?
* Transport layer (layer 4) protocol
* User Datagram Protocol
* It doesn't:
  * Establish a connection between devices
  * Care if the receiver can currently accept data
  * Guarantee that data will arrive, or in arrive in the correct order

### Why UDP?
* Simple and fast; "spray and pray"
* Used by DHCP and DNS for simple requests and replies
* Used when some data loss doesn't matter, like streaming 

### Ports
* Source and Destination ports are included in Layer 4 headers
* Socket: [IP address]:[Port number]
  * Each port identifies a specific software process or app
* Ephemeral ports are random ports picked by a client, not connected to a specific service

## UDP and DHCP Slides

### DHCP Operations
* Uses UDP to broadcast a DHCP Discover packet to find a server
* DHCP uses two UDP port numbers
  * UDP port 67 is the destination port of a DHCP server
  * UDP port 68 is used by the client

### DHCP Initialization 
  * D.O.R.A. 
  * Needs Request and Acknowledgement to confirm that the offer was received, and due to other possible DHCP servers

### DHCP Renewal and Rebinding
  * Renewal: Process for client to renew it's accessing dynamic IP
    * Renewal time value is 50% of the lease period
    * Unicast message to existing server
  * Rebind: Process for client to find a new dynamic IP if it was not renewed
    * Rebind time value is 87.5% of the lease period
    * Broadcast message to local network

### DHCP Forwarding/Relaying
  * DHCP servers aren't always on a local network
  * When a DHCP Discover packet is broadcasted from a client, a given Layer 3 device can be configured as a DHCP relayer to forward it to a valid server
