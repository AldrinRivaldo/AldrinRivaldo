# Aldrin Rivaldo Kumakauw

**Network engineering** · Telecommunication Engineering at Telkom University · Indonesia

I build network labs to answer a practical question. When a link fails, which path takes over, and how long do users lose connectivity?

[AIONA 01 · Network design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design) · [AIONA 02 · WAN resiliency](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency) · [Spine–Leaf](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab) · [Cisco Packet Tracer](https://github.com/AldrinRivaldo/cisco-enterprise-superlab)

## [AIONA 01 · Enterprise Network Design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design)

**4 sites · 15 VLANs · 22 network prefixes**

How much address space will each site need if headcount grows by 30%? I planned for **880 to 1,144 employees**, sized each VLAN and checked the proposed prefixes for overlap. The WAN design gave me a primary path and a backup path to test in Project 02.

[Repository](https://github.com/AldrinRivaldo/aiona-enterprise-network-design) · [High-level design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design/blob/main/docs/architecture/high-level-design.md) · [Low-level design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design/blob/main/docs/architecture/low-level-design.md)

## [AIONA 02 · Multi-Vendor WAN Resiliency](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency)

**MikroTik RouterOS · FRRouting · GNS3 · Python**

I tested the Jakarta–Bandung backup path across **10 OSPF failover trials**. Traffic took the same alternate route in both scenarios, yet a silent failure interrupted service for almost 30 times as long on average.

| Failure scenario | Mean interruption | Lost probes |
|---|---:|---:|
| Link suspended | 1.16 s | 29 / 1,750 |
| Silent failure | 34.40 s | 860 / 1,750 |

I estimated interruption from consecutive missed pings at 200 ms intervals and verified that traffic returned to the primary path after restoration.

[Repository](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency) · [Trial data](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/analysis/trials.csv) · [Failover chart](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/analysis/failover.png) · [Test evidence](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/evidence/failover/README.md)

[Explore the AIONA series and roadmap →](https://github.com/AldrinRivaldo/aiona-enterprise-lab)

## [Spine–Leaf fabric](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab)

**2 spines · 4 leaves · 6 leaf pairs**

I modeled a dual-ISP WAN and a data center fabric in GNS3. After removing either spine from the model, my Python check still found a two-link path for every leaf pair. This checks topology connectivity. EVPN–VXLAN remains a proposed overlay.

[Fabric design](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab/blob/main/docs/design.md) · [Validation scope](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab/blob/main/docs/validation.md)

## [Cisco Packet Tracer](https://github.com/AldrinRivaldo/cisco-enterprise-superlab)

Four AgunaCourse exercises with device configurations, topology diagrams and verification steps. Open a diagram to inspect the corresponding IOS commands.

| [**01 · VLANs and ACLs**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [**02 · OSPF and EIGRP**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
|---|---|
| [![VLANs and ACLs](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/01.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [![OSPF and EIGRP](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/02.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
| [**03 · Wireless and NAT**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md) | [**04 · EtherChannel and HSRP**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md) |
| [![Wireless and NAT](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/03.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md) | [![EtherChannel and HSRP](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/04.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md) |

---

## [Cisco Meraki Client VPN](https://github.com/AldrinRivaldo/cisco-meraki-client-vpn)

During an IT infrastructure internship, I configured and tested remote access. This case study explains how I used a TCP connectivity check and what remained unconfirmed about the connection failure.

**Infrastructure experience** · DHCP, group policies, bandwidth management and wireless coverage analysis.

**Lab tools** · Ubuntu Linux, GNS3, Docker, QEMU/KVM, Python, Git and Wireshark
