https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15

* CIDR block: range of IP addresses
  * represented with CIDR notation
  * too large and it's wasteful, too small and you won't have enough IPs to fit your needs
* a CIDR block looks like 10.0.0.0/16, where '16' is the 'mask'
* the larger the mask, the smaller the range
  * view this [CIDR calculator](http://www.subnet-calculator.com/cidr.php)


https://www.comptia.org/blog/security-awareness-training-network-segmentation

* network segmentation "discourages lazy threat actors"
* network segmentation is when "different parts of a computer network, or network zones, are separated by devices like bridges, switches and routers"
* benefits of network segmentation:
  * limits access privileges
  * protects network from "widespread cyberattacks"
  * increases network performance (less users in each zone)
  * improved access control for internal and external network security
  * better analytics around network monitoring, access, and devices
  * endpoint device protection
* if your systems are separated, then a breach on one system does not mean a breach on every system
* most cybercriminals like to look for easy targets, which means they will likely move on when they experience network segmentation
* types of network zones:
  * users
  * screened subnet: websites and other internet accessible resources
  * guest network
  * IT workstations: used for testing; non-administrative
  * servers by department: limits the spread of malware
  * VoIP/communications: boosts performance; common attack surface
  * traditional physical security: cameras, ID scanners, etc.
  * industrial control systems: systems like HVAC
  * customer databases
* IDS/IPS: Intrusion Detection/Prevention System
  * allow these tools to monitor both internal and external systems
* the only companies that don't need network segmentation are those who operate entirely with SaaS, or those who operate entirely offline (no IT services required)
* without network segmentation, malicious actors can move laterally through your entire network
* network segmentation is more costly and time-consuming, but the benefits are staggering