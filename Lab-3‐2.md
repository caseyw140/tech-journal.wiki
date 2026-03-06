#Lab 3-2 – Exploring Broadcast Domains Tech Journal

## Summary
In this lab, I used Wireshark to capture and analyze ICMP ping traffic to both a remote server (Google DNS) and a local neighbor, observing how MAC addresses change depending on whether traffic stays within the LAN or crosses to another network.

---

## Useful Commands

| Command | Purpose |
|---|---|
| `ping 8.8.8.8` | Ping Google's public DNS server to generate traffic to a remote network |
| `ping <neighbor-IP>` | Ping a local machine on the same LAN |
| `arp -a` | View the ARP cache |
| `arp -d` | Flush the ARP cache |

**Wireshark display filter for ICMP traffic only:**
```
icmp
```

**Wireshark display filter for traffic to/from a specific IP:**
```
ip.addr == 8.8.8.8
```

---

## Deliverable 1 – ICMP Response from Google

**Source MAC:** `08:00:27:1e:eb:01`
**Destination MAC:** `00:00:5e:00:01:ca`

<img width="619" height="549" alt="image" src="https://github.com/user-attachments/assets/96edbebe-7861-4187-908a-cd6cb275d2c7" />

**Does the source MAC look familiar? Is it Google's MAC address?**

Yes, the source MAC (`08:00:27:1e:eb:01`) is familiar from prior labs because it belongs to the default gateway, not Google's server. ARP only operates within a local network. When a packet is destined for an external address like `8.8.8.8`, your machine doesn't ARP for Google. Instead, it sends the packet to the default gateway, which then routes it to the internet. You can never see Google's actual MAC address from your LAN.

---

## Deliverable 2 – ICMP Reply from Neighbor

<img width="617" height="547" alt="image" src="https://github.com/user-attachments/assets/5e088a56-b2e8-4d94-b77b-9f6f40027a58" />

In the ping reply from my neighbor, the source MAC is my neighbor's MAC address, and the destination MAC is my own MAC address. Because we are on the same LAN, no gateway is involved, and the traffic goes directly between our two machines. This means the MAC addresses are visible in the capture.

---

## Deliverable 3 – Does the Captured MAC Match My Partner's MAC?

No, the MAC address visible in my Wireshark capture did not match the MAC address my partner read off their own machine. This is because each device has its own unique MAC address burned into its NIC (Network Interface Card). What I see in my capture is the MAC that my partner's machine uses, which should match.

---

## Deliverable 4 – Comparing MACs on Both Workstations

**My workstation:**
- Source MAC: `08:00:27:1e:eb:01`
- Destination MAC: `00:00:5e:00:01:ca`

<img width="617" height="215" alt="image" src="https://github.com/user-attachments/assets/717d7034-1841-466d-8c08-26f8a9d28bfd" />

**Partner's workstation:**
- Source MAC: `00:00:5e:00:01:ca`
- Destination MAC: `08:00:27:1e:eb:01`

<img width="617" height="235" alt="image" src="https://github.com/user-attachments/assets/c77a060f-be8b-48ff-87f3-30c341c33570" />

---

## Deliverable 5 – Why Are the MACs Different?

The source and destination MAC addresses are flipped between my capture and my partner's capture, and this is completely expected. When I send a ping, I am the source and my partner is the destination, so my machine stamps its own MAC as source and my partner's MAC as destination. On my partner's machine, they see the exact same packet, but from their perspective, it arrived to them so the source is me and the destination is them.

---

## Reflections

- The most important takeaway from this lab is that MAC addresses only have local significance. Once traffic leaves your LAN and crosses a router, the Layer 2 header is completely replaced. This is why you see your gateway's MAC in traffic to Google, not Google's.
- ARP is the glue that maps IP addresses to MAC addresses within a LAN. Without it, Layer 3 routing and Layer 2 delivery could not work together.

---

## Problems & Troubleshooting

| Problem | Solution |
|---|---|
| Couldn't see partner's traffic in Wireshark | Made sure to start the capture before pinging |
