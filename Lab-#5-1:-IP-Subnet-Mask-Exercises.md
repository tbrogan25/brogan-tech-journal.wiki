* In this lab, I converted IP addresses and subnet masks in decimal form to binary form, examined an IP's network and host IDs, and performed subnet mask slash notation.
* Converting a single octet within an IP address from decimal to binary:
    * Because there are eight bits in an IP's octet each with a corresponding power of 2, find the highest power of 2 that can be subtracted from the decimal number, mark it with a '1,' and fill all higher values (if at all) with a '0.' This is because they are larger than the decimal number and shouldn't be included in the binary format.
    * Then move to the next-smallest power of 2. Can it be subtracted from the remaining number? If yes, mark that value with a '1' and go on to the next value.
    * If you encounter a value that is bigger than the remaining decimal number, mark it with a '0' and move on until you find a value that can be subtracted from it. Do this with all eight bits/values. Your result should be an eight-bit binary number that equates to the decimal number.
* To find the network and host ID within an IP address, I:
    * Examine the subnet mask and quickly convert it to binary
    * All bits with the value '1' are included in the network ID
    * All bits with the value '0' are included in the host ID
    * Example:
        * Subnet mask: 255.255.255.0. What's the host ID of 8.8.8.8?
        * Subnet mask in binary: 11111111.11111111.11111111.00000000
        * Therefore, the host ID is the last octet, and is thus 0.0.0.8.
* To create a subnet ID within an IP address, I:
    * Add bits from the host ID to the existing network ID, elongating the existing subnet mask