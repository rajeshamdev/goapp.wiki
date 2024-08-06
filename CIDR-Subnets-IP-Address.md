# Key Concepts of CIDR

**CIDR** (Classless Inter-Domain Routing)** is a method for allocating IP addresses and routing Internet Protocol packets.

## CIDR Notation

 * CIDR notation specifies IP addresses and their associated network prefix in a compact form.
 * It is written as an IP address followed by a slash and a number, e.g., 192.168.1.0/24.
 * The number after the slash (/24 in this case) represents the number of bits in the subnet
   mask that are used for the network portion of the address.

## Subnet Mask

 * CIDR replaces traditional class-based subnet masks with a more flexible way to define the network
   and host portions of an IP address.
 * For example, in 192.168.1.0/24, the /24 means:
     *  `the first 24 bits are used for the network address`
     *  `remaining 8 bits are used for host addresses within that network`.

**CIDR Notation Examples**

 * 10.0.0.0/8:
      * This is a very large network with 16,777,216 IP addresses. The /8 means the first 8 bit
        are the network portion, which leaves 24 bits for hosts.

 * 192.168.1.0/24:
      * This is a common subnet size in home and small office networks. The /24 means 24 bits are
        used for the network portion, leaving 8 bits for hosts, providing a total of 256 IP addresses
       (including network and broadcast addresses).

 * 172.16.0.0/16:
      * This provides 65,536 IP addresses. The /16 indicates that the first 16 bits are the network
        portion, leaving 16 bits for host addresses.

## Finding Available IP addresses from CIDR:

Lets take an example: find the available IP addresses for 10.0.0.0/22

1. Subnet Mask for /22:
   * The subnet mask is `255.255.252.0` (or /22), which means:
       * The first 22 bits are network bits.
       * The remaining 10 bits are for hosts.
Note: there are 4 octets (octet is 8 bits). Max value in octet is (2^8-1 = 255). In /22 CIDR, 3rd octet 2 bits taken out.
So the max value is 255 - 3 (for the last 2 bits) = 252. This is the reason why subnet mask is 255.255.252.0

1. Number of Host Bits:
   * For a /22 network, there are 32−22=10 host bits.

1. Total IP Addresses:
   * The total number of IP addresses is calculated as `2^10`, which equals 1,024.

**IP Range Breakdown**
 * Network Address: 10.0.0.0
 * Broadcast Address: 10.0.3.255
 * Usable IP Addresses: The range excludes the network and broadcast addresses, so the usable IP addresses
   are from 10.0.0.1 to 10.0.3.254.

**Summary**: 
 * Total Number of IP Addresses in the Range 10.0.0.0 to 10.0.3.255: 1,024 
 * This includes the network address (10.0.0.0) and the broadcast address (10.0.3.255).
 * Usable IP Addresses: 1,022 (from 10.0.0.1 to 10.0.3.254).


# 3 subnets in 3 AZ. Each subnet with 1024 IP address range:

Let's assume the initial IP 10.0.0.0. 

1. VPC CIDR Block 10.0.0.0/19. This allocates 8K IPs satisfying the required 6K IPs.
1. Subnet Size Required: /22 CIDR block to allocate 1,024 per subnet.
1. Subnet 1:
   * CIRD Block: 10.0.0.0/22
   * Range:      10.0.0.0 to 10.0.3.255
1. Subnet 2
   * CIRD Block: 10.0.4.0/22
   * Range:      10.0.4.0 to 10.0.7.255
1. Subnet 3
   * CIRD Block: 10.0.8.0/22
   * Range:      10.0.8.0 to 10.0.11.255
1. Subnet 4
    * CIRD Block: 10.0.12.0/22
    * Range:      10.0.12.0 to 10.0.15.255
1. Subnet 5:
    * CIRD Block: 10.0.16.0/22
    * Range:      10.0.16.0 to 10.0.19.255

1. Subnet 6:
     * CIRD Block: 10.0.20.0/22
     * Range:      10.0.20.0 to 10.0.23.255
