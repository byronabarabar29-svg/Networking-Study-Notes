#Networking 04-12-2026

--- 
used to send packet from a single device to a selected group of device

[[IPV4]] multicast addresses have a range from 224.0.0.0 - 239.255.255.255

- Only the selected devices within the multicast group can process the selected packet

Multicast transmission reduces traffic by allowing a host to send a single packet to a selected set of hosts that subscribe to a multicast group.

Hosts that receive particular multicast packets are called **multicast clients**. The multicast clients use services requested by a client program to subscribe to the multicast group.

Each multicast group is represented by a single [[IPV4]] multicast destination address. When an [[IPV4]] host subscribes to a multicast group, the host processes packets addressed to this multicast address, and packets addressed to its uniquely allocated [[Unicast]] address.

Routing [[PROTOCOLS]] such as OSPF use multicast transmissions. For example, routers enabled with OSPF communicate with each other using the reserved OSPF multicast address 224.0.0.5. Only devices enabled with OSPF will process these packets with 224.0.0.5 as the destination [[IPV4]] address. All other devices will ignore these packets.