---
aliases:
  - Dynamic Host Configuration Protocol
---
#Networking 04-12-2026

--- 
Dynamic Host Configuration Protocol

found in [[APPLICATION LAYER|Layer 7]]
is a network protocol that automatically assigns [[IP]] addresses and network settings (such as subnet masks, default gateways, and [[DNS]] servers) to devices joining a network. Using [[UDP]] ports 67 (server) and 68 (client), it eliminates manual [[IP]] configuration and reduces address conflicts.

### How it works
- the source device sends a dhcp discover packet and the dhcp server replies with a dhcp offer

## DHCP Process
- **1. DHCP Discover:** A new or reconnecting device has no [[IP]] address yet, so it broadcasts a **DHCP Discover** message across the local network to find available DHCP servers.
- **2. DHCP Offer:** A DHCP server receives the [[Broadcast]], reserves an available [[IP]] from its address pool, and replies with a **DHCP Offer** containing the proposed [[IP]] address, [[Subnet Mask]], [[Default Gateway]], [[DNS]] servers, and lease duration.
- **3. DHCP Request:** The client chooses an offer (usually the first one received) and broadcasts a **DHCP Request** to formally accept that server's offer—which also lets any other responding servers know their offers were declined. 
- **4. DHCP Acknowledge (ACK):** The selected DHCP server finalizes the lease in its records and sends a **DHCP ACK** confirming the [[IP]] assignment and network settings, allowing the client to configure its interface and connect.