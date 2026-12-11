# Cisco Networking Labs

A hands-on collection of networking exercises built with **Cisco Packet Tracer** while learning networking fundamentals and preparing for **CCNA**.

The goal of this repository is to document practical work, preserve Packet Tracer project files, and demonstrate networking concepts through reproducible labs.

## Repository Contents

| Lab | Topic | Status |
|---|---|---|
| 01 | Basic LAN — connecting two PCs through a switch | Project archive uploaded |

### Lab 01 — Basic LAN

**Objective:** Build a simple switched LAN by connecting two end devices to a switch.

**Devices**
- 2 PCs
- 1 Cisco switch
- Copper straight-through Ethernet connections

**Connections**
| End device | End-device interface | Switch interface |
|---|---|---|
| PC0 | FastEthernet0 | FastEthernet1/1 |
| PC1 | FastEthernet0 | FastEthernet2/1 |

> Note: The switch interface names above describe the port selection used in this Packet Tracer exercise. Interface names can vary by switch model.

**File:** [Basic-LAN.zip](./Basic-LAN.zip)

**What this lab practises**
- Selecting the correct Ethernet cable
- Identifying FastEthernet interfaces
- Connecting end devices to a switch
- Recognising link-status indicators in Packet Tracer

**Validation checklist**
- [ ] Both PCs are connected to the switch.
- [ ] Link indicators become green after the interfaces initialise.
- [ ] Configure IP addresses on both PCs in the same subnet.
- [ ] Test connectivity with `ping` and record the result.

*Only mark validation items complete after performing the corresponding checks.*

## Planned Learning Path

The following are planned exercises, not yet completed labs.

1. **Basic LAN** — PC-to-switch connections
2. **IPv4 Addressing** — IP address, subnet mask and default gateway
3. **LAN Connectivity** — verify communication with `ping`
4. **Switching Basics** — MAC address table and interface status
5. **VLANs and Trunking** — segment a switched network
6. **Inter-VLAN Routing** — enable communication between VLANs
7. **Static Routing** — configure routes between networks
8. **Dynamic Routing** — practise routing protocol fundamentals
9. **Network Services** — DHCP and DNS fundamentals
10. **Troubleshooting** — diagnose common connectivity problems

## Tools

- Cisco Packet Tracer
- Git and GitHub
- Command-line tools such as `ping` and `ipconfig`

## Repository Structure

As the collection grows, labs will be organised like this:

```text
Cisco-Networking-Labs/
├── README.md
├── 01-Basic-LAN/
│   ├── Basic-LAN.pkt
│   ├── topology.png
│   └── README.md
├── 02-IPv4-Addressing/
├── 03-LAN-Connectivity/
├── 04-Switching-Basics/
└── ...
```

## How to Use

1. Download or clone this repository.
2. Extract the lab archive when needed.
3. Open the Packet Tracer project in Cisco Packet Tracer.
4. Follow the lab objective and validation checklist.
5. Save your completed work and document any configuration or troubleshooting notes.

## About

This is a personal learning portfolio documenting practical networking exercises, CCNA preparation, and continuous progress in computer networking.

**Author:** [Cibin Vincent](https://github.com/vincentcibin-a11y)

---

If you find an issue or have a suggestion, feel free to open an issue or submit a pull request.
