#Networking 04-12-2026

--- 
 - is the first version of the [[IP]] ([[IP]]) as a standalone specification.

### Characteristics / Types of Transmission
1.) [[Unicast]] - the destination of the packet is only destined for a single device
2.) [[Broadcast]] - the destination of the packet is destined for all devices in a network
3.) [[Multicast]] - used to send packet from a single device to a selected group of device

#### PRIVATE IP RANGE
![[Pasted image 20261204113306.png]]

- PRIVATE IF PWEDE NAA SYA SULOD SA USA KA NETWORK
### Types

![[[[IP]] CLASSES.png]]

- **Class A LOOPBACK:** First octet `1–126` (`127.x.x.x` is reserved for loopback); default mask `255.0.0.0` (`/8`) for very large networks.
- **Class B MEDIUM:** First octet `128–191`; default mask `255.255.0.0` (`/16`) for medium-sized networks.
- **Class C SMALL:** First octet `192–223`; default mask `255.255.255.0` (`/24`) for small networks.
- **Class D [[Multicast]]:** First octet `224–239`; used for multicasting.
- **Class E EXPERIMENTAL:** First octet `240–255`; reserved for experimental or future use
- **Link-Local Address (`169.254.0.0/16` in IPv4, `fe80::/10` in [[IPv6]]):** Used for communication with **other devices on the same local network segment or link**

## PROTOCOLS
1.) [[DHCP]]


### **Summary: IPv4 Hierarchical Addressing**
- An IPv4 address is a **32-bit address** divided into two parts:
- **Network portion:** Identifies the network.
- **Host portion:** Identifies a specific device within that network.
- A **[[Subnet Mask]]** determines which part of an IPv4 address represents the network and which represents the host.

- Example:

- [[IP]] Address: `192.168.5.11`
- [[Subnet Mask]]: `255.255.255.0`
- Network Portion: `192.168.5`
- Host Portion: `11`

Devices with the same network portion can communicate directly within the same network.
Devices belonging to different logical networks need a **[[Router]]** to communicate with each other.
Multiple logical networks can exist on a single physical network if they have different network portions.

**Key Concept:**
Hierarchical addressing allows routers to identify and route traffic between networks without needing to know the location of every individual device

provides 4,294,967,296 (232) unique addresses, but large blocks are reserved for special networking purposes. 

This quantity of unique addresses is not large enough to meet the needs of the global Internet, which has caused a significant issue known as IPv4 address exhaustion "IPv4 address exhaustion" during the ongoing transition to [[IPv6]].