---
aliases:
  - subnet mask
---
#Networking 04-12-2026

--- 
a 32-bit number that pairs with an [[IPV4]] address to separate the **network portion** from the **host portion**

### Common IPv4 Subnet Masks

| CIDR  | Subnet Mask       | Total IPs  | Usable Hosts |
| ----- | ----------------- | ---------- | ------------ |
| `/8`  | `255.0.0.0`       | 16,777,216 | 16,777,214   |
| `/16` | `255.255.0.0`     | 65,536     | 65,534       |
| `/24` | `255.255.255.0`   | 256        | 254          |
| `/25` | `255.255.255.128` | 128        | 126          |
| `/26` | `255.255.255.192` | 64         | 62           |
| `/30` | `255.255.255.252` | 4          | 2            |
