# Lab 2: Observing Traffic in a Simple LAN

## Summary
In this lab, I used Wireshark to capture and analyze network traffic on a local area network (LAN), specifically examining ICMP ping packets to understand MAC address communication between my workstation and both the default gateway and external hosts.

---

## Useful Commands

### Network Configuration Commands
```bash
# Windows - Display network adapter configuration
ipconfig /all

# Linux - Display routing table and default gateway
ip route show
```

### Ping Commands
```bash
# Ping the default gateway
ping 192.168.1.250

# Ping external website by domain name
ping www.timeslive.co.za
```

### Wireshark Display Filters
```
# Filter for ICMP packets only
icmp

# Filter for specific protocols
arp
tcp
udp
```

---

## Problems Encountered and Troubleshooting

**No major problems encountered during this lab.** Some notes for future reference:

1. **Wireshark Interface Selection**: Make sure to select the correct network interface when starting a capture. The interface with active traffic will show a live graph.

2. **Stopping Capture Timing**: Stop the Wireshark capture immediately after the ping command completes to avoid unnecessary background traffic in the results.

---

## Lab-Specific Observations and Answers

### Part I: Ping to Default Gateway (192.168.1.250)

**ICMP Ping Request Packet:**
- **Source MAC Address:** 08:00:27:1e:eb:01 
- **Destination MAC Address:** 08:00:27:1e:eb:01
<img width="630" height="657" alt="image" src="https://github.com/user-attachments/assets/7071781b-95a0-41e2-adce-71897812dcb2" />

**ICMP Ping Reply Packet:**
- **Source MAC Address:** JuniperNetwo_f7:de:30 (0c:59:9c:f7:de:30)
- **Destination MAC Address:** 08:00:27:1e:eb:01 (PCSSystemtec)
<img width="624" height="688" alt="image" src="https://github.com/user-attachments/assets/bd66a05b-1a4f-4b02-95b7-70b06350737e" />

**MAC Addresses Identified:**
- **My Workstation's NIC MAC Address:** 08:00:27:1e:eb:01
- **Default Gateway Router Interface MAC Address:** 0c:59:9c:f7:de:30 (JuniperNetwo manufacturer)

---

### Part II: Ping to External Host (www.timeslive.co.za)

**Question: What is the first IPv4 IP address from the site?
- First IPv4 IP Address from site: 2.18.67.76

**ICMP Ping Request to External Host:**
- **Source MAC Address:** 08:00:27:1e:eb:01 (PCSSystemtec - my workstation)
- **Destination MAC Address:** 08:00:27:1e:eb:01

<img width="624" height="487" alt="image" src="https://github.com/user-attachments/assets/123704cc-6219-4f94-8bb6-ba7f162e1f17" />

**Comparison and Discussion:**

When comparing the MAC addresses between pinging the default gateway versus pinging an external host:

- **Source MAC Address:** Remained the same in both captures (08:00:27:1e:eb:01) - which is expected as it's always my workstation's NIC.

- **Destination MAC Address:** The destination MAC address is the same in both scenarios because all traffic leaving my local network must go through the default gateway router first. Even though I was pinging an external IP address (2.18.67.76), my workstation can not communicate directly with hosts outside the LAN. Instead, it sends the packet to the default gateway's MAC address, and the router handles forwarding the packet to the external network.

---

## Conceptual Understanding

### What is a MAC Address?

A **MAC (Media Access Control) address** is a unique hardware identifier assigned to a network interface card (NIC). It operates at Layer 2 (Data Link Layer) of the OSI model.

**Components of a MAC Address:**
- **Format:** 48-bit address typically displayed as 6 pairs of hexadecimal digits (e.g., 08:00:27:1e:eb:01)
- **Structure:**
  - First 3 bytes (24 bits): **Organizationally Unique Identifier (OUI)** - identifies the manufacturer
  - Last 3 bytes (24 bits): **Device Identifier** - unique to the specific device

### How to Get a MAC Address

**Windows:**
```bash
ipconfig /all
```

**Linux:**
```bash
ip link show
```

**In Wireshark:**
- Expand the "Ethernet II" section of any captured packet
- Source and Destination MAC addresses are displayed

---

### What is Wireshark and How to Use It

**Wireshark** is a free, open-source network protocol analyzer that captures and displays network traffic in real-time. It's used for network troubleshooting and analysis.

**Basic Wireshark Usage:**

1. **Start Capture:**
   - Open Wireshark
   - Select the network interface to monitor
   - Click the blue shark fin icon to start capturing

2. **Stop Capture:**
   - Click the red square icon to stop capturing packets

3. **Apply Display Filters:**
   - Type filter expression in the display filter bar at the top
   - Press Enter or click the arrow to apply
   - Common filters include: `icmp`, `tcp`, `udp`, `arp`, `http`, `dns`

4. **Examine Packets:**
   - Click on any packet in the packet list to view details
   - The middle pane shows the packet's protocol layers
