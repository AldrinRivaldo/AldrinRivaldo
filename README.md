# Aldrin Rivaldo Kumakauw

**Network engineering** · Telecommunication Engineering at Telkom University · Indonesia

I build network labs to answer a practical question. When a link fails, which path takes over, and how long do users lose connectivity?

[01  AIONA](https://github.com/AldrinRivaldo/aiona-enterprise-lab)  ·  [02  Spine–Leaf](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab)  ·  [03  Cisco Packet Tracer](https://github.com/AldrinRivaldo/cisco-enterprise-superlab)

## 01  /  [AIONA Enterprise Lab](https://github.com/AldrinRivaldo/aiona-enterprise-lab)

I designed a four-site network for growth from **880 to 1,144 employees**. I then built the Jakarta–Bandung WAN in GNS3 with MikroTik RouterOS and FRRouting to test the backup path.

[![Mean estimated interruption was 1.16 seconds for link suspension and 34.40 seconds for silent failure](wan-comparison.svg)](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/analysis/failover.png)

Both failures sent traffic through the same transit router. Silent failure interrupted service for **about 30 times as long** on average. I estimated the interruption from consecutive missed pings at 200 ms intervals.

| Stage | Engineering work | Artifacts |
|---|---|---|
| [Network design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design) | Sized 15 VLANs and checked 22 prefixes for overlap | [Design document](https://github.com/AldrinRivaldo/aiona-enterprise-network-design/blob/main/docs/architecture/high-level-design.md) |
| [WAN resiliency](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency) | Compared 10 OSPF trials and verified the return to the primary path | [Data](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/analysis/trials.csv) · [Evidence](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/evidence/failover/README.md) |

## 02  /  [Spine–Leaf fabric](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab)

**2 spines · 4 leaves · 6 leaf pairs**

I modeled a dual-ISP WAN and a data center fabric in GNS3. After removing either spine from the model, my Python check still found a two-link path for every leaf pair. This checks topology connectivity. EVPN–VXLAN remains a proposed overlay.

[Fabric design](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab/blob/main/docs/design.md) · [Validation scope](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab/blob/main/docs/validation.md)

## 03  /  [Cisco Packet Tracer](https://github.com/AldrinRivaldo/cisco-enterprise-superlab)

Four AgunaCourse exercises with device configurations, topology diagrams and verification steps. Open a diagram to inspect the corresponding IOS commands.

| [**01 · VLANs and ACLs**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [**02 · OSPF and EIGRP**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
|---|---|
| [![VLANs and ACLs](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/01.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [![OSPF and EIGRP](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/02.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
| [**03 · Wireless and NAT**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md) | [**04 · EtherChannel and HSRP**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md) |
| [![Wireless and NAT](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/03.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md) | [![EtherChannel and HSRP](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/04.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md) |

---

**Infrastructure experience** · At Hotel NEO KBP, I worked with Cisco Meraki client VPN, DHCP, group policies and bandwidth limits. I used wireless heatmaps to examine coverage and possible interference.

**Lab tools** · Ubuntu Linux, GNS3, Docker, QEMU/KVM, Python, Git and Wireshark
