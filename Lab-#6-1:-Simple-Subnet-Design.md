* If I must support X equal-sized subnets, I will need to include (2^? >= X) bits in my subnet ID.
    * For example, if I am tasked with supporting 5 equal-sized subnets, I will determine how many bits support 5 subnets.
    * To do this, I will ask myself, "2 to the power of what number is equal to or greater than 5?"
    * Because the answer is 2^3 (which equals 8), I know that 3 bits are necessary to create my 5 subnets.
    * 3 bits allow for 8 possible combinations
        * 000
        * 001
        * 010
        * 011
        * 100
        * 101
        * 110
        * 111
