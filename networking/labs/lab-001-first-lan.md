# Lab 001 – First LAN and ARP Analysis

## 1. Objective

Build a basic Local Area Network (LAN) using Cisco Packet Tracer and verify communication between two computers connected through an Ethernet switch.

The lab also explores IPv4 addressing, MAC addresses, ICMP connectivity testing, and the Address Resolution Protocol (ARP).

## 2. Environment and Technologies

- **Simulation Tool:** Cisco Packet Tracer 9.0
- **Network Device:** Cisco Catalyst 2960 Switch
- **End Devices:** 2 PCs
- **Network Type:** Ethernet LAN
- **Protocol:** IPv4

## 3. Network Topology

The network consists of two PCs connected to a central switch using Copper Straight-Through Ethernet cables.

## 4. IP Addressing Configuration

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | Not configured |
| PC1 | 192.168.10.20 | 255.255.255.0 | Not configured |

**Network Address:** 192.168.10.0/24

Both devices belong to the same IPv4 subnet and can communicate directly without a router.

## 5. Connectivity Testing

Connectivity was verified using the `ping` command.

**Test from PC0 to PC1:**

```bash
ping 192.168.10.20
```

**Results:**

- Packets Sent: 4
- Packets Received: 4
- Packet Loss: 0%
- Average Round Trip Time: 3 ms

**Test from PC1 to PC0:**

```bash
ping 192.168.10.10
```

Communication was successful in both directions.

## 6. ARP Analysis

The Address Resolution Protocol (ARP) maps IPv4 addresses to MAC addresses within a local network.

The ARP table was inspected using:

```bash
arp -a
```

**PC0 ARP Table:**

| IPv4 Address | MAC Address | Type |
|---|---|---|
| 192.168.10.20 | 0001.43CB.6563 | Dynamic |

**PC1 ARP Table:**

| IPv4 Address | MAC Address | Type |
|---|---|---|
| 192.168.10.10 | 00D0.FF02.87DE | Dynamic |

These entries demonstrate that both computers learned the MAC address associated with the other computer's IPv4 address.

## 7. Key Concepts Learned

- LAN fundamentals and Ethernet connectivity.
- IPv4 addressing and subnet masks.
- Private IPv4 addressing.
- Basic operation of an Ethernet switch.
- ICMP connectivity testing using `ping`.
- ARP address resolution and dynamic ARP table entries.
- The relationship between IPv4 and MAC addresses.

## 8. Conclusion

A functional Ethernet LAN was successfully configured using Cisco Packet Tracer.

Both computers communicated successfully through the switch, with no packet loss.

The lab demonstrated how IPv4 addressing, Ethernet switching, ICMP, and ARP work together to enable communication between devices on the same local network.

---

**Certification Alignment:** CompTIA Network+ N10-009

**Domain:** 1.0 – Networking Concepts

**Lab Status:** Completed