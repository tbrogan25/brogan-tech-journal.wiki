# Week 4 Notes

## IP and ICMP Slides

### Internet Protocol (IP)
* Layer 3 is responsible for delivering messages between devices on different networks using IP
* IP can fragment IP datagrams (due to Layer 1 and 2 max. frame sizes) that can be reassembled upon receiving

### IP Headers 
* IP headers need:
  * Source and destination IP addresses
  * Fragmentation info for data integrity
  * Next protocol

#### Time to Live (TTL)
* TTL field determines how many hops a packet will reach before being dropped
* If this didn't exist and a packet was sent to a nonexistent address, it could be lost and would continue hopping forever
* 255 is the max value and is decreased by one as it passes each router
* Router discards packet when TTL reaches 0 and sends a 'Time expired' message to the original sender
* **```Traceroute``` works by setting the TTL for a packet to 1 and sending it towards the destination host. The first hop will send a "time exceeded" response (TTL=0) and the sending machine now knows the IP address of the first hop.**

Then the tracing machine generates a new packet with TTL 2, and uses the response to determine the machine 2 hops away, and so on.

### Internet Control Messaging Protocol (ICMP)
* Used for health/maintenance and delivering system messages
* Ping requests and replies as well as error messages 
  * 'Time exceeded' 
  * 'Destination unreachable'

#### ICMP Packet Header
* Type field followed by Code field
  * [Type number determines main problem while the Code provides more information](https://www.iana.org/assignments/icmp-parameters/icmp-parameters.xhtml)
  * Type 0: Echo Reply (no codes)
  * Type 3: Destination Unreachable (Code 3: Port Unreachable)

## Routing and Routing Protocols

### Why Routers?
* Routers transfer packets from network to network using the IP network addresses found in Layer 3 headers
* Stores table of network addresses and the IP address of the next router in that direction
* Only the address of the next router closer to the destination IP is necessary

### Routing Tables
* For each routing table entry, it needs to have:
  * Network address
  * Subnet mask of the network
  * Next Hop IP address to get to that specific network
  * Router Interface to send the data from
* Example Entry: 153.104.0.0 255.255.0.0 50.50.10.5 2
* If a destination network is not in a router's table, it's sent to a default route
* Tables can be manually configured or utilize routing protocols to receive and send table data

### Routing Protocols

#### Distance Vector Protocols
* Protocols that determine route preference based on number of hops
* Routing Information Protocol (RIP)
  * Broadcast routing tables to directly-connected routers every 30 seconds
  * Route preference is based on the number of hops to a destination
  * Used for smaller networks but not scalable; too many noisy broadcasts

#### Link State Protocols
* Protocols that determine route preference based on bandwidth between hops
* Open Shortest Path First (OSPF)
  * Only send routing tables to directly-connected routers with any changes or updates
  * Send "hello" messages to each other every 10 seconds to ensure the route is active

























