# Cisco Packet Tracer Lab - Basic Network Connectivity

## Lab Summary
In this lab, I installed and used Cisco Packet Tracer to deploy network devices, connect them with cables, configure IP addressing, and verify connectivity by pinging between two PCs.

## Commands / Instructions Used

### Network Setup
- Used Cisco Packet Tracer to place PCs and a switch in the workspace
- Connected devices using copper straight-through cables

### IP Configuration
Configured IP addresses under **PC > Config > FastEthernet0**
- **PC0:** 192.168.3.100 / 255.255.255.0
- **PC1:** 192.168.3.200 / 255.255.255.0

<img width="575" height="429" alt="image" src="https://github.com/user-attachments/assets/f950c1e7-a41e-4216-8629-7452af4ea955" />


### Connectivity Testing
- Accessed the command line via **PC > Desktop > Command Prompt**
- Used the command:
  ```
  ping 192.168.3.200
  ```
  to test connectivity between PC0 and PC1
<img width="634" height="474" alt="image" src="https://github.com/user-attachments/assets/fc392ac4-f7b3-4363-9a97-fdc7bae52e28" />

## Problems Encountered & Troubleshooting
Initially, the ping failed because one of the PCs was not configured with the correct IP address. I fixed this by double-checking the IP and subnet mask settings on both PCs and ensuring the correct cables were connected to the switch. After correcting the configuration, the ping was successful and replies were received.

