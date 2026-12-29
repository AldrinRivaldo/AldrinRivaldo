# Aldrin Rivaldo Kumakauw

**Telecommunication Engineering undergraduate at Telkom University** · Indonesia

I build network labs to study routing and service availability. In my Jakarta–Bandung lab, I compared two ways a WAN link can fail. Traffic recovered through the same alternate router in all ten trials, but the duration of the interruption depended on how the link failed.

## [AIONA Enterprise Lab](https://github.com/AldrinRivaldo/aiona-enterprise-lab)

AIONA models four sites in Indonesia. I designed the network for growth from **880 to 1,144 employees**, then tested the WAN design in GNS3.

| Project | Result |
| --- | --- |
| [01 · Network design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design) | I checked 22 prefixes for overlap and sized 15 VLANs across four sites. |
| [02 · WAN resiliency](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency) | Estimated interruption averaged **1.16 s** with a suspended link and **34.40 s** when the link stayed up but dropped every packet. |

[Trial data](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/analysis/trials.csv) · [Failover and restoration](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/evidence/failover/README.md) · [Project roadmap](https://github.com/AldrinRivaldo/aiona-enterprise-lab/blob/main/docs/roadmap.md)

## [Cisco Enterprise Superlab](https://github.com/AldrinRivaldo/cisco-enterprise-superlab)

I used four Packet Tracer labs to study access control, OSPF and EIGRP route exchange, NAT and link aggregation. Each topology links to its IOS examples.

| [01 · VLANs and ACLs](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [02 · OSPF and EIGRP](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
|:---:|:---:|
| [![Access control](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/01.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [![Redistribution](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/02.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
| **[03 · Wireless and NAT](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md)** | **[04 · EtherChannel](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md)** |
| [![Wireless and NAT](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/03.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md) | [![Link aggregation](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/04.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md) |

## [Junos · Dual-ISP WAN and EVPN–VXLAN design](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab)

I modeled a two-spine, four-leaf fabric in GNS3. A Python topology check found a two-link path for all six leaf pairs after either spine was removed. The repository separates the routing baseline from the proposed EVPN–VXLAN overlay.

## Infrastructure experience

During my IT infrastructure internship at Hotel NEO KBP, I worked with Cisco Meraki client VPN, DHCP, group policies and bandwidth limits. I also used wireless heatmaps to examine coverage and potential interference.

**Lab tools** · Ubuntu Linux, GNS3, Cisco Packet Tracer, Docker, QEMU/KVM, Python, Git, Wireshark and tcpdump
