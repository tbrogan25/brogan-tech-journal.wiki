* What is required for devices on different VLANs to ping each other?
    * A properly-configured router is needed to act as a gateway between different VLANs as each VLAN is essentially a different subnet with unique network addresses.
    * Only one switch needs to directly connect to the router, which then has the following commands inputted:
         * 'config terminal'
         * 'interface FastEthernet0/4'
         * 'switchport trunk native vlan 10'
         * 'switchport nonegotiate'