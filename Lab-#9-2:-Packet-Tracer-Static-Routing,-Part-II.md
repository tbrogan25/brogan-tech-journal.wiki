* In this lab, I configured multiple networks across two separate routers along with each of their routing tables to ensure cross-network communication.
* How do you enter a static route through the command-line interface? (i.e., what command do you use, and what information does the command include?)
    * Type the "enable" command, then "config terminal" to enter Config mode
    * Type "ip route [destination network address] [destination network's subnet mask] [next hop IP address]]"
        * Ex: "ip route 154.103.20.0 255.255.255.0 50.50.100.0"
        * This command means that, to successfully send a message to a machine within the 154.103.20.0 network with the 255.255.255.0 subnet mask, it must first be forwarded to the router with the 50.50.100.0 address.