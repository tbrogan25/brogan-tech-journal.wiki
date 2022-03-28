* In this lab, I used Packet Tracer to configure multiple routers with RIPv2 and visualize how the protocol physically sends packets regarding interconnected networks.
* How do you enable RIPv2 on a router?
    * Open the CLI
    * "enable"
    * "config terminal"
    * "router rip"
    * "version 2"
* What networks should a RIP-enabled router advertise?
    * Only the networks it is directly connected to.
* What command do you use to advertise a network?
    * "network [network address of directly connected network]"
* How do you view the PDU details of a packet in Simulation Mode?
    * Enable the RIP checkbox in the "Edit Filters" button
    * Use the "Capture then Forward" button to show the physical packet movements
    * In the right-hand Simulation Panel, click on a desired RIP packet
    * In the resulting window, go to the "Outbound PDU Details" tab
    * Look for the "Rip Route Packet" sections of the packet, which detail the advertised network addresses and corresponding details