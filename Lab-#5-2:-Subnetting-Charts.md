* What steps would you take to subnet a network?
    * First, determine how many hosts are needed on each subnet or, if the subnets will be equally sized, determine how many bits from the host ID are needed for the subnet ID for the desired amount of subnets.
    * Use a VLSM table to determine which subnet mask is needed to support a specific number of hosts
    * Starting with the largest subnet, choose a suitable network address and determine the range of IPs that are available on that subnet.
    * Use the next available subnet and choose the corresponding network address. Do this with each subnet.
    * Determine all useable IPs on each subnet, as well as the network address and broadcast address.
* Given a subnet network address, how would you determine...
    * The broadcast address?
    * The range of usable IP addresses?