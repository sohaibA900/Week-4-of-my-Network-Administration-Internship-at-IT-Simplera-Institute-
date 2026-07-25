# Week 4 - Enterprise Network Security and Access Control

Network Administration Internship - IT-Simplera Institute
Intern: Sohaib Ahmad | Supervisor: Jawad Qayum (Senior Network Administrator, CCNA/CCNP Enterprise)

## Overview

This lab implements a secure enterprise network in GNS3 using Cisco IOS and IOU devices, applying industry-standard security controls across Layer 2 and Layer 3, secure remote management, and general device hardening.

## Objectives

- Design and implement a secure enterprise network using Cisco IOS and GNS3
- Configure and verify Standard, Extended, and Named ACLs to control traffic
- Implement Layer 2 security: Port Security, DHCP Snooping, BPDU Guard, Root Guard, PortFast
- Configure secure remote management via SSH and apply device hardening (password encryption, secure console/VTY, disabling unused services)
- Test, verify, and troubleshoot all security configurations

## Topology

```
                R1 (edge router)
                     | e4/0
                     | e0/0
                   IOU1 (L3 core)
              e0/1 /            \ e0/2
              e0/0/               \e0/0
           IOU2 (access)       IOU3 (access)
          e0/1 |    | e0/2    e0/1 |    | e0/2
              PC1   PC2           PC3   PC4
           (VLAN10) (VLAN20)   (VLAN10) (VLAN20)
```

| Local Device | Local Port | Remote Device | Remote Port |
|---|---|---|---|
| R1 | e4/0 | IOU1 | e0/0 |
| IOU1 | e0/1 | IOU2 | e0/0 |
| IOU1 | e0/2 | IOU3 | e0/0 |
| IOU2 | e0/1 | PC1 | e0 |
| IOU2 | e0/2 | PC2 | e0 |
| IOU3 | e0/1 | PC3 | e0 |
| IOU3 | e0/2 | PC4 | e0 |

## IP Addressing

| Device / Host | Interface | IP Address | Subnet Mask | VLAN | Gateway |
|---|---|---|---|---|---|
| IOU1 | VLAN 10 (SVI) | 192.168.10.1 | 255.255.255.0 | 10 | - |
| IOU1 | VLAN 20 (SVI) | 192.168.20.1 | 255.255.255.0 | 20 | - |
| IOU1 | Ethernet0/0 | 10.10.10.1 | 255.255.255.252 | - | - |
| R1 | Ethernet4/0 | 10.10.10.2 | 255.255.255.252 | - | - |
| PC1 | e0 | 192.168.10.10 | 255.255.255.0 | 10 | 192.168.10.1 |
| PC2 | e0 | 192.168.20.1 | 255.255.255.0 | 20 | 192.168.20.1 |
| PC3 | e0 | 192.168.10.20 | 255.255.255.0 | 10 | 192.168.10.1 |
| PC4 | e0 | 192.168.20.2 | 255.255.255.0 | 20 | 192.168.20.1 |

## Security Features Implemented

**Layer 3 / ACLs**
- Named extended ACL `BLOCK_SALES_TO_HR` on IOU1 - denies VLAN 20 -> VLAN 10 traffic, permits all else
- Named extended ACL `EDGE_IN` on R1 - permits only SSH and ICMP inbound, denies/logs the rest

**Layer 2 Security** (IOU2, IOU3 access ports)
- Port Security - max 1 MAC, sticky learning, restrict violation
- DHCP Snooping - enabled per-VLAN, uplinks to core trusted
- BPDU Guard + PortFast on all access ports
- Root Guard on IOU1 trunk ports, IOU1 forced as root bridge (priority 4096)

**Remote Management / Hardening**
- SSH version 2 only, Telnet disabled on all VTY lines
- Local authentication (`login local`), enable secret, `service password-encryption`
- Console and VTY exec-timeouts set
- HTTP/HTTPS server, CDP, and PAD service disabled

## Repository Structure

```
week4-network-security/
├── README.md
├── configs/
│   ├── R1.txt
│   ├── IOU1.txt
│   ├── IOU2.txt
│   └── IOU3.txt
├── Week4_Report.docx
└── screenshots/
    ├── vlan-trunk-verification.png
    ├── acl-hitcounts.png
    ├── port-security-dhcp-snooping.png
    ├── ssh-verification.png
    └── ping-tests.png
```

## Verification

| Test | Expected Result |
|---|---|
| `show vlan brief` / `show interfaces trunk` | VLANs 10/20 active, trunks up |
| `show ip route` on IOU1 | Connected routes for both VLANs |
| `show port-security interface e0/1` | Status: Secure-up |
| `show ip dhcp snooping binding` | Bindings on access ports only |
| `show access-lists` | Hit counters increment on BLOCK_SALES_TO_HR |
| PC1 <-> PC3 (same VLAN) | Ping succeeds |
| PC2 -> PC1 (Sales -> HR) | Ping fails (ACL) |
| PC1 -> PC2 (HR -> Sales) | Ping succeeds |
| `ssh admin@192.168.10.1` | Connects, prompts for password |

## Tools Used

GNS3 - Cisco IOU L2 image, Cisco IOS router (c3725) - PuTTY - VPCS

## Next Steps

Firewall implementation using Cisco ASA / IOS Zone-Based Firewall (ZBFW), building on the ACL concepts from this lab.
