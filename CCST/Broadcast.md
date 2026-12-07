#Networking 04-12-2026

--- 
Broadcast transmission refers to a device sending a message to all the devices on a network in one-to-all communications.

A broadcast packet has a destination [[IP]] address with all ones (1s) in the host portion, or 32 one (1) bits.

**Note:** [[IPV4]] uses broadcast packets. However, there are no broadcast packets with [[IPv6]].

A broadcast packet must be processed by all devices in the same broadcast domain. A broadcast domain identifies all hosts on the same network segment. A broadcast may be directed or limited. A directed broadcast is sent to all hosts on a specific network. For example, a host on the 172.16.4.0/24 network sends a packet to 172.16.4.255. A limited broadcast is sent to 255.255.255.255. By default, routers do not forward broadcasts.