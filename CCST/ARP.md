---
aliases:
  - Address Resolution Protocol
---
#Networking 04-12-2026

--- 
Address Resolution Protocol
a networking protocol that maps a device's logical [[IPV4]] address to its physical [[MAC]] address on a [[LAN]] ([[LAN]])

ARP Sends [[Data Link Layer]] Broadcasts to a known [[IPV4]] address on the local network to discover associated [[MAC]] address

Found in [[Data Link Layer|Layer 2]]

#### THE ARP PROCESS
ARP uses a three step process to discover and store the [[MAC]] address of a host on the local network when only the [[IPV4]] address of the host is known:

1. The sending host creates and sends a frame addressed to a [[Broadcast]] [[MAC]] address. Contained in the frame is a message with the [[IPV4]] address of the intended destination host.
2. Each host on the network receives the [[Broadcast]] frame and compares the [[IPV4]] address inside the message with its configured [[IPV4]] address. The host with the matching [[IPV4]] address sends its [[MAC]] address back to the original sending host.
3. The sending host receives the message and stores the [[MAC]] address and [[IPV4]] address information in a table called an ==🔴ARP table==.

When the sending host has the [[MAC]] address of the destination host in its ARP table, it can send frames directly to the destination without doing an ARP request. Because ==ARP messages rely on [[Broadcast]] frames to deliver the requests, all hosts in the local [[IPV4]] network must be in the same [[Broadcast]] domain==.

ARP maps **destination [[IPV4]] address** ([[IP]]) to its corresponding **destination [[MAC]] address** (physical hardware address)

![[Pasted image 20261207172914.png]]
