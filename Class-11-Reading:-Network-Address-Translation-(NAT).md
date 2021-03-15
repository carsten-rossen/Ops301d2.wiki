https://www.geeksforgeeks.org/network-address-translation-nat/

* NAT allows several devices to connect to the internet through one IP address.
  * requires the private IP address to be translated to a public IP address
  * masks the port number of the host with other port numbers
* NAT operates on a router or firewall
* ICMP: Internet Control Message Protocol
* Inside address: address that must be translated
* Outside address: network address 

Good topology image: https://media.geeksforgeeks.org/wp-content/uploads/stati1c.png

* There are 3 ways to configure NAT:
  1. Static NAT
  2. Dynamic NAT
  3. Port Address Translation (PAT)
* Advantages of NAT:
  * conserves legally registered IP addresses
  * added privacy
  * no address renumbering when a network evolves
* Disadvantages:
  * translation results in switching path delays
  * certain applications will not function while NAT is enabled
  * complicates tunneling protocols such as IPsec
  * forces routers to tamper with port numbers