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
