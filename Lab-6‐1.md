## Summary
 
PPC uses the private class B space of 172.16.0.0/16.  Currently all hosts are on the same network which is causing hate and discontent due to network performance impacts (hence, the sacking of Henry).  Here is some information which may help you in designing your subnet scheme.
 
---
 
## Deliverable 2 – Packet Tracer Network Build
 
Using the starter file, I built out the network by adding two PCs to each switch and configuring IP addresses as follows:
 
- **PC-A (First PC):** Assigned the 2nd available IP in the subnet
- **PC-B (Second PC):** Assigned the last valid IP in the subnet
- **Default Gateway:** Set to the 1st available IP in each subnet (pre-configured on the router interfaces)
### PDU Test Results
 
All five PDU tests were completed successfully and captured in a single screenshot:
 
| PDU Test | Result |
|----------|--------|
| Accounting First → Sales First | Success |
| Sales Last → Manufacturing Last | Success |
| HR First → Engineering First | Success |
| Engineering Last → Sales Last | Success |
| HR Last → Accounting Last | Success |
 
> 
<img width="620" height="482" alt="image" src="https://github.com/user-attachments/assets/3b987dd0-76ac-4134-9e2f-ab1b5a1bf4f9" />

 
---
 
## Deliverable 3 – Reflection
 
The most challenging part of this lab was ensuring that each PC was assigned the correct IP address and default gateway. Having five different subnets with each having with different sizes and address ranges made it was easy to mix up which IP belonged to which subnet.
 
One mistake I initially made was confusing the last valid host IP with the broadcast address. I had to slow down and double check my chart, but after things went smoothly. In the future, I'll remember to double check in advance and save myself the headache of finding it later.
 
