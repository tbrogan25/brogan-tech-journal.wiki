* In this lab, I converted IP addresses and subnet masks in decimal form to binary form, examined an IP's network and host IDs, and performed subnet mask slash notation.
* Converting a single octet within an IP address from decimal to binary:
    * Because there are eight bits in an IP's octet each with a corresponding power of 2, find the highest power of 2 that can be subtracted from the decimal number, mark it with a '1,' and fill all higher values (if at all) with a '0.' This is because they are larger than the decimal number and shouldn't be included in the binary format.
    * Then move to the next-smallest power of 2. Can it be subtracted from the remaining number? If yes, mark that value with a '1' and go on to the next value.
* How do you find the network and host ID within an IP address?
* How do you create a subnet ID within an IP address?