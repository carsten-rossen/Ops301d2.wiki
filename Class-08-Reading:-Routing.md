* NIC: Network Interface Controller
* VirtualBox VMs can use up to 8 network adapters.
* There are 6 virtual adapter types in VirtualBox
  1. AMD PCnet-PCI II
  2. AMD PCnet-FAST III
  3. Intel PRO/1000 MT Desktop
  4. Intel PRO/1000 T Server
  5. Intel PRO/1000 MT Server
  6. Paravirtualized Network Adapter
* Types of network modes (in the dropdown menu for each adapter in VBox settings:
  1. Not attached: like unplugging your ethernet
  2. NAT: Uses the physical network adapter of the VBox host as an external network interface
  3. NAT Network: VBox creates a virtual switch which then routes to the VM.
  4. Bridged adapter: routes from physical NIC
  5. Internal Network: routes from a VM to a virtual switch, which then routes to the VMs
  6. Host-only: routes from a virtual network adapter

https://www.nakivo.com/blog/virtualbox-network-setting-guide/