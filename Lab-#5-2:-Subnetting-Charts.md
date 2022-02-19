* What steps would you take to subnet a network?
    * First, determine how many hosts are needed on each subnet or, if the subnets will be equally sized, determine how many bits from the host ID are needed for the subnet ID for the desired amount of subnets.
    * Use a VLSM table to determine which subnet mask is needed to support a specific number of hosts
    * Starting with the largest subnet, choose a suitable network address and determine the range of IPs that are available on that subnet.
    * Use the next available subnet and choose the corresponding network address. Do this with each subnet.
    * Determine all useable IPs on each subnet, as well as the network address and broadcast address.
* Given a subnet network address, how would you determine...
    * The broadcast address?
        * It is the highest possible IP in a subnet.
        * For example, in the 192.168.0.1/24 subnet, the broadcast address would be 192.168.0.255. There is no higher possible IP as this subnet can only support 254 hosts.
    * The range of usable IP addresses?
        * It is the total amount of IPs minus 2. Therefore, using the last subnet as an example, the range of usable IPs would be 254. 2^8 is equal to 256; 256 - 2 is 254.