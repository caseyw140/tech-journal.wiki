## Summary
In this lab, I used Wireshark to capture and analyze ARP (Address Resolution Protocol) traffic, observing how Layer 2 MAC addresses and Layer 3 IP addresses work together on a local network.

---

## Useful Commands

| Command | Purpose |
|---|---|
| `arp -a` | Display the current ARP cache |
| `arp -d` | Clear/flush the ARP cache (Windows) |
| `netsh interface ip delete arpcache` | Alternative ARP cache flush (Windows, if `arp -d` fails) |
| `sudo ip -s -s neigh flush all` | Flush ARP cache on Linux |
| `arp -n` | View ARP cache on Linux |
| `ping <IP>` | Send ICMP echo to trigger ARP resolution |

**Wireshark display filter for ARP traffic only:**
```
arp
```

**Wireshark display filter for ARP traffic related to a specific IP:**
```
arp.src.proto_ipv4 == <neighbor-IP> || arp.dst.proto_ipv4 == <neighbor-IP>
```

---

## Deliverable 1 – ARP Broadcast (Finding the Gateway's MAC)

> *Screenshot showing the ARP broadcast packet with source and destination MAC addresses.*

**[Insert screenshot here]**

Key observations:
- **Source MAC**: My machine's MAC address
- **Destination MAC**: `ff:ff:ff:ff:ff:ff` (broadcast — sent to all devices on the LAN)
- This broadcast asks *"Who has \<gateway IP\>? Tell \<my IP\>."*

---

## Deliverable 2 – ARP Reply from the Gateway

> *Screenshot showing the ARP reply packet with the gateway's MAC address.*

**[Insert screenshot here]**

Key observations:
- The gateway responds directly (unicast) back to my machine
- The reply contains the gateway's MAC address
- After this exchange, the mapping is stored in my ARP cache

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

> *Screenshot showing ARP traffic filtered to a specific neighbor.*

**[Insert screenshot here]**

Wireshark filter used:
```
arp.src.proto_ipv4 == <neighbor-IP> || arp.dst.proto_ipv4 == <neighbor-IP>
```

---

## Deliverable 5 – ARP Request/Reply Diagram

> *Hand-drawn diagram of the ARP sequence between my machine and my neighbor.*

**[Insert photo of diagram here]**

The sequence follows this general flow:

```
My Machine                          Neighbor's Machine
    |                                       |
    |--- ARP Request (broadcast) ---------->|
    |    "Who has <neighbor IP>? Tell me."  |
    |                                       |
    |<-- ARP Reply (unicast) ---------------|
    |    "<neighbor IP> is at <MAC>."       |
    |                                       |
    |--- ICMP Ping (now using MAC) -------->|
    |<-- ICMP Reply ------------------------|
```

---

## Deliverable 6 – Pinging 8.8.8.8 (Google DNS) — Thought Experiment

**Question:** Can you see the MAC address of the Google DNS server in the ARP traffic?

**Answer:** No — you cannot see Google's MAC address, and you won't see an ARP request for `8.8.8.8` at all.

**Why?** ARP only operates within a local network (LAN/subnet). When you ping `8.8.8.8`, your system recognizes it is outside your subnet. Instead of ARP-requesting Google's MAC directly, your machine sends an ARP request for your **default gateway's** MAC address. The gateway then handles forwarding the packet out to the internet. Google's servers are completely unreachable by ARP — they exist on a different network entirely.

---

## Reflections

- ARP is essential for bridging the gap between IP addresses (Layer 3) and MAC addresses (Layer 2) within a LAN.
- The broadcast nature of ARP requests means every device on the subnet receives them — this is worth keeping in mind for network security (ARP spoofing/poisoning exploits this).
- Flushing the ARP cache before captures is critical to observing the full ARP handshake, since a cached entry means no ARP request is needed.
- On Linux, `sudo ip -s -s neigh flush all` is the modern replacement for the older `arp -d` command.
- Wireshark's display filters make isolating specific protocol traffic fast and easy — `arp` alone is sufficient to filter all ARP packets.

---

## Problems & Troubleshooting

| Problem | Solution |
|---|---|
| `arp -d` returned "permission denied" or didn't work | Used `netsh interface ip delete arpcache` on Windows as an alternative; on Linux, used `sudo ip -s -s neigh flush all` |
| ARP traffic not visible in Wireshark | Confirmed the correct network interface was selected before starting the capture |
| No ARP packets seen after pinging 8.8.8.8 | Expected — ARP for external IPs targets the gateway, not the remote host; filtered for gateway IP instead |