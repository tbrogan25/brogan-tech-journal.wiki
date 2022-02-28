* For NAT, we'll need to define the "inside" and "outside" interfaces for the "inside" devices that want to share an "outside" IP address.
* When sending a packet from inside a network to outside of it, its source IP address will change based upon the interface (similar to how source and destination MAC addresses change over transmission!). For example, the source IP address within the inside interface is the device's private IP, however when the packet arrives at the outside interface, its source IP address changes to the public NAT address.

* "Simulation" mode in the bottom-right of Packet Tracer allows you to see the physical movement of packets over networks.
* For NAT to be successful, we have to:
    * Define the inside and outside interfaces for devices 
        * Router(config)# interface FastEthernet0/0
        * Router(config-if)# ip nat outside
        * (For the first command, any desired interface can be used and for the second, it can be set to "outside" or "inside").
    * Create and name an address pool for the desired public IP addresses that will be translated to
        * Router(config)#ip nat pool champ 216.93.144.50 216.93.144.50 netmask 255.255.255.0
    * Create and name an address list for the IP addresses that will be using the public NAT address
        * Router(config)#access-list 1 permit 192.168.3.0 0.0.0.255
    * Assign both the address pool and address list to the interfaces, basically saying that the address list of devices on the inside interface can be translated to the address pool for public communication.
* To view the NAT table of a router, type:
    *  Router#sh ip nat translations 