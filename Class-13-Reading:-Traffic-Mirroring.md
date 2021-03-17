https://accedian.com/blog/capture-network-traffic-span-vs-tap/

* SPAN: port mirroring
  * forwarding copies of network traffic to the monitoring device
  * must set source ports and destination ports
* benefits of port mirroring (SPAN)
  * inexpensive
  * can capture several ports at once
  * can be remotely configured
* cons of port mirroring (SPAN)
  * requires a lot of CPU power
  * risk of not receiving data or dropping traffic
* TAP: Terminal Access Point
  * placed between two hardwired devices
  * cables connected to the TAPs A and B port, and the TAP copies all the data that flows through it
* advantages of TAPs:
  * no risk of dropped packets
  * monitors all packets
  * provides full visibility
* cons of TAPs:
  * may require two listening interfaces on the analysis device
  * costly