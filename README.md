# Aldrin Rivaldo Kumakauw

**Network engineering** · Telecommunication Engineering at Telkom University · Indonesia

I build network labs to answer a practical question. When a link fails, which path takes over, and how long do users lose connectivity?

[01 · AIONA](#01--aiona) · [02 · Cisco Meraki](#02--cisco-meraki) · [03 · Spine–Leaf](#fabric) · [04 · Cisco Packet Tracer](#packet-tracer) · [05 · Wi-Fi Heatmaps](#wifi-coverage)

## 01 / AIONA

### [AIONA 01 · Enterprise Network Design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design)

**4 sites · 15 VLANs · 22 network prefixes**

How much address space will each site need if headcount grows by 30%? I planned for **880 to 1,144 employees**, sized each VLAN and checked the proposed prefixes for overlap. The WAN design gave me a primary path and a backup path to test in Project 02.

[Repository](https://github.com/AldrinRivaldo/aiona-enterprise-network-design) · [High-level design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design/blob/main/docs/architecture/high-level-design.md) · [Low-level design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design/blob/main/docs/architecture/low-level-design.md)

### [AIONA 02 · Multi-Vendor WAN Resiliency](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency)

**MikroTik RouterOS · FRRouting · GNS3 · Python**

I tested the Jakarta–Bandung backup path across **10 OSPF failover trials**. Traffic took the same alternate route in both scenarios, yet a silent failure interrupted service for almost 30 times as long on average.

| Failure scenario | Mean interruption | Lost probes |
|---|---:|---:|
| Link suspended | 1.16 s | 29 / 1,750 |
| Silent failure | 34.40 s | 860 / 1,750 |

I estimated interruption from consecutive missed pings at 200 ms intervals and verified that traffic returned to the primary path after restoration.

[Repository](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency) · [Trial data](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/analysis/trials.csv) · [Failover chart](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/analysis/failover.png) · [Test evidence](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency/blob/main/evidence/failover/README.md)

[Explore the AIONA series and roadmap →](https://github.com/AldrinRivaldo/aiona-enterprise-lab)

## 02 / Cisco Meraki

| Project | What I configured | Dashboard evidence |
|---|---|---|
| [**01 · Client VPN**](https://github.com/AldrinRivaldo/cisco-meraki-client-vpn) | L2TP/IPsec remote access from Windows | [Connected session · 6 min 36 s](https://github.com/AldrinRivaldo/cisco-meraki-client-vpn#session-evidence) |
| [**02 · Group Policy & Traffic Shaping**](https://github.com/AldrinRivaldo/cisco-meraki-group-policy-traffic-shaping) | Guest bandwidth limits and four Layer 3 deny rules | [Policy editor and VLAN preview](https://github.com/AldrinRivaldo/cisco-meraki-group-policy-traffic-shaping) |
| [**03 · DHCP & IP Address Management**](https://github.com/AldrinRivaldo/cisco-meraki-dhcp-ipam) | One-day DHCP lease and individual MAC-to-IP mappings | [94 fixed assignment rows](https://github.com/AldrinRivaldo/cisco-meraki-dhcp-ipam#evidence-index) |

<a id="fabric"></a>

## 03 / [Spine–Leaf fabric](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab)

**2 spines · 4 leaves · 6 leaf pairs**

I modeled a dual-ISP WAN and a data center fabric in GNS3. After removing either spine from the model, my Python check still found a two-link path for every leaf pair. This checks topology connectivity. EVPN–VXLAN remains a proposed overlay.

[Fabric design](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab/blob/main/docs/design.md) · [Validation scope](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab/blob/main/docs/validation.md)

<a id="packet-tracer"></a>

## 04 / [Cisco Packet Tracer](https://github.com/AldrinRivaldo/cisco-enterprise-superlab)

Four AgunaCourse exercises with device configurations, topology diagrams and verification steps. Open a diagram to inspect the corresponding IOS commands.

| [**01 · VLANs and ACLs**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [**02 · OSPF and EIGRP**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
|---|---|
| [![VLANs and ACLs](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/01.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/01/README.md) | [![OSPF and EIGRP](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/02.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/02/README.md) |
| [**03 · Wireless and NAT**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md) | [**04 · EtherChannel and HSRP**](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md) |
| [![Wireless and NAT](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/03.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/03/README.md) | [![EtherChannel and HSRP](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/topologies/04.webp?raw=true)](https://github.com/AldrinRivaldo/cisco-enterprise-superlab/blob/main/configs/04/README.md) |

---

**Infrastructure experience** · DHCP, group policies, bandwidth management and wireless coverage analysis.

**Lab tools** · Ubuntu Linux, GNS3, Docker, QEMU/KVM, Python, Git and Wireshark

<a id="wifi-coverage"></a>

## 05 / [Wi-Fi Coverage Heatmaps](https://github.com/AldrinRivaldo/wireless-coverage-heatmap)

I compared 2.4 GHz and 5 GHz signal predictions across two indoor layouts. At 5 GHz, **81% of Area A** and **80% of Area B** fell in the green category. I used the remaining areas to plan field checks.

| [Area A · 5 GHz](https://github.com/AldrinRivaldo/wireless-coverage-heatmap#area-a) | [Area B · 5 GHz](https://github.com/AldrinRivaldo/wireless-coverage-heatmap#area-b) |
|---|---|
| [![Area A](https://github.com/AldrinRivaldo/wireless-coverage-heatmap/blob/HEAD/evidence/a-5ghz.png?raw=true)](https://github.com/AldrinRivaldo/wireless-coverage-heatmap#area-a) | [![Area B](https://github.com/AldrinRivaldo/wireless-coverage-heatmap/blob/HEAD/evidence/b-5ghz.png?raw=true)](https://github.com/AldrinRivaldo/wireless-coverage-heatmap#area-b) |

[Compare all four heatmaps](https://github.com/AldrinRivaldo/wireless-coverage-heatmap) · [Field verification plan](https://github.com/AldrinRivaldo/wireless-coverage-heatmap#field-verification-plan)
