# Week 8 Notes

## IPv6 Slides

### IPv6 Features
* Address Size: 128 bits AKA 16 bytes to accommodate growth of Internet-connected devices
* Headers: Includes both standard headers and optional extension headers for extra IP data
  * 2x bigger than IPv4 header but has fewer fields

#### Header Fields
* Hop Limit: corresponds to TTL field in IPv4
* Next Header: specifies type of info that follows the current header/layer
  * Specifies the type of extension header if it exists, and specifies the next protocol if it doesn't

#### Packet Formats
* Fixed-size 40-byte base headers reduce destination processing time because the size is expected

#### Address Notation
* Colon hexadecimal notation with each 16 bits separated by colons
* Example: 3ffe:1900:4545:3:200:f8ff:fe21:67cf
* Leading zeros can be omitted, where :0003: is written as :3:
* A double colon (::) can be used only once to replace a field full of zeros
  * fe80::200:f8ff:fe21:67cf
* 8 groups of 16 bits, separated by colons

#### Address Format
* 64-bit network prefix, equivalent to Network ID
  * 48-bit routing prefix assigned to an organization
  * 16-bits for subnetting
* 64-bit host ID
* Net masks still use CIDR notation but in written notation, it's comprised of the maximum bit value, 'f'
  * ffff:ffff:ffff:ffff:0000:0000:0000:0000; AKA /64
* Fourth grouping, which is still part of the Net ID, determines subnets
* Stateless Address Autoconfiguration (SLAAC) allows hosts to assign a host ID without a DHCP server
* MAC address (48 bits) is included in host ID
  * FFFE is added between the OUI and device ID to bump the host ID section to 64 bits instead of 48



