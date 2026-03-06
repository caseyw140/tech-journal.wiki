## Summary
In this lab, I used Wireshark to capture and analyze ARP (Address Resolution Protocol) traffic, observing how Layer 2 MAC addresses and Layer 3 IP addresses work together on a local network.

---

## Useful Commands

| Command | Purpose |
|---|---|
| `arp -a` | Display the current ARP cache |
| `arp -d` | Clear/flush the ARP cache (Windows) |
| `netsh interface ip delete arpcache` | Alternative ARP cache flush (Windows, if `arp -d` fails) |
| `ping <IP>` | Send ICMP echo to trigger ARP resolution |

**Wireshark display filter for ARP traffic only:**
```
arp
```

---

## Deliverable 1 – ARP Broadcast

<img width="623" height="391" alt="image" src="https://github.com/user-attachments/assets/04355ac0-d490-42d0-8b49-e8817ec0e35d" />

Key observations:
- **Source MAC**: My machine's MAC address
- **Destination MAC**: `ff:ff:ff:ff:ff:ff` (broadcast — sent to all devices on the LAN)
- This broadcast asks *"Who has \<gateway IP\>? Tell \<my IP\>."*

---

## Deliverable 2 – ARP Reply from the Gateway

<img width="625" height="400" alt="image" src="https://github.com/user-attachments/assets/bb4affb2-e886-4462-8dbd-705fb01b6d21" />

Key observations:
- The gateway responds directly back to my machine
- The reply contains the gateway's MAC address

---

## Deliverable 3 – ARP Request vs. ARP Reply Messages

| | ARP Request | ARP Reply |
|---|---|---|
| **Who sends it?** | The requesting host (broadcast) | The target host (unicast) |
| **Message** | *"Who has \<target IP\>? Tell \<my IP\>."* | *"\<target IP\> is at \<target MAC\>."* |
| **Destination** | `ff:ff:ff:ff:ff:ff` (all devices) | Directly back to requester |
| **Purpose** | Discover MAC address for a known IP | Provide MAC address to requester |

---

## Deliverable 4 – ARP Filter for Neighbor's Traffic

Wireshark filter used:
```
arp (neighbor's IP)
```

---

## Deliverable 5 – ARP Request/Reply Diagram 

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/8012f68b-c2cb-4272-ae3a-1433dbc5abfe" />

---

## Reflections

- ARP is essential for bridging the gap between IP addresses and MAC addresses within a LAN.
- The broadcast of ARP requests means every device on the subnet receives them. This is worth keeping in mind for network security.
- Flushing the ARP cache before captures is critical to observing the full ARP handshake, since a cached entry means no ARP request is needed.
