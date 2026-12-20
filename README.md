# Enterprise Network Design & Implementation (CCNA Capstone)

A multi-site enterprise network designed, implemented, configured, tested, and troubleshot using **Cisco Packet Tracer**.

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-049FD9?style=flat-square&logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/Track-CCNA-22c55e?style=flat-square)

---

## Project Overview

This capstone project demonstrates end-to-end enterprise networking across multiple functional segments:

- **HQ1** — Multi-VLAN LAN with Layer 3 routing toward the WAN/core
- **HQ2** — VLAN-segmented site routed to the rest of the enterprise infrastructure
- **Server / SP Office** — Internal servers connected to the WAN with **Static NAT** for public access
- **Users Network** — Dynamic client addressing via **DHCP** (IP, default gateway, DNS)
- **Public Network** — External segment validating **Static NAT** translation across the core WAN
- **Core WAN** — Central connectivity coordinated via `Core_Router6`

![Network Overview](Screenshot%202026-09-30%20140037.png)

---

## Key Implementations

| Category | Technologies & Configurations |
|---|---|
| **Addressing & Switching** | VLSM subnetting, VLAN segmentation, 802.1Q trunking, Inter-VLAN Routing, LACP EtherChannel |
| **Dynamic Routing** | OSPF (Process ID `1`, Area `0`, explicit Router IDs) |
| **Network Services** | DHCP server pools for client addressing; Static NAT (`192.168.1.2` → `203.0.0.10`) |
| **Device Hardening** | SSH remote access, local user authentication, Console & VTY security, Enable Secret, password encryption |
| **Verification & Testing** | Gateway checks, cross-site & end-to-end pings, OSPF neighbor verification, NAT/DHCP checks |

---

## Troubleshooting Highlights

- Resolved **VLAN communication failures** caused by missing Layer 3 routing configuration.
- Resolved **WAN access issues** related to private addressing and Static NAT mapping.
- Fixed **DHCP client gateway issues** where leases were assigned without the required default gateway.

---

## Repository Contents

- [`Network_Design_Verification_Report.pdf`](Network_Design_Verification_Report.pdf) — Full design & verification report
- [`Suuply chain Network.pkt`](Suuply%20chain%20Network.pkt) — Cisco Packet Tracer topology file
- Verification screenshots (`Screenshot 2026-09-30 *.png`)

<details>
<summary><b>View Verification Screenshots</b></summary>

![](Screenshot%202026-09-30%20140118.png)
![](Screenshot%202026-09-30%20140145.png)
![](Screenshot%202026-09-30%20140219.png)
![](Screenshot%202026-09-30%20140240.png)
![](Screenshot%202026-09-30%20140330.png)
![](Screenshot%202026-09-30%20140501.png)
![](Screenshot%202026-09-30%20140617.png)
![](Screenshot%202026-09-30%20140748.png)

</details>

---

## Credits

- **Author:** [Youssef Salah](https://github.com/eng-youssef1)
- **Instructor:** Eng. Saher Waleed
