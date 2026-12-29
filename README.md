# Aldrin Rivaldo Kumakauw

**Telecommunication Engineering undergraduate at Telkom University** · Indonesia

I build network labs to understand how routing decisions affect the people using a network. My current focus is WAN resiliency across MikroTik and FRRouting, from the routes each device learns to the path traffic takes when a link fails.

## [AIONA Enterprise Lab](https://github.com/AldrinRivaldo/aiona-enterprise-lab)

AIONA is a simulated enterprise with **four sites and 1,144 employees**. I use the same network throughout a 15-project roadmap, starting with address planning and moving toward monitoring and automation.

| Project | Engineering question | Progress |
| --- | --- | --- |
| [01 · Network design](https://github.com/AldrinRivaldo/aiona-enterprise-network-design) | How should we size subnets for 30% workforce growth? | Documented 15 VLANs and checked 22 prefixes for overlap with Python. |
| [02 · WAN resiliency](https://github.com/AldrinRivaldo/aiona-multivendor-wan-resiliency) | Which route carries Jakarta–Bandung traffic if the preferred link fails? | Established an OSPF adjacency between MikroTik CHR and FRRouting. Documenting failover and recovery. |

[Explore the roadmap](https://github.com/AldrinRivaldo/aiona-enterprise-lab/blob/main/docs/roadmap.md) · [Review the test plan](https://github.com/AldrinRivaldo/aiona-enterprise-lab/blob/main/docs/verification.md)

## [Independent lab · Junos, BGP and EVPN–VXLAN](https://github.com/AldrinRivaldo/junos-evpn-vxlan-lab)

I modeled a dual-ISP network with two spines and four leaves in GNS3. A Python check showed that all six leaf pairs retain a two-link path when either spine is removed from the model. The lab documents the Junos routing configuration, the proposed EVPN–VXLAN overlay and the live tests needed to verify forwarding.

## Infrastructure experience

During my IT infrastructure internship at Hotel NEO KBP, I worked with Cisco Meraki client VPN, DHCP, group policies and bandwidth limits. I also used wireless heatmaps to examine coverage and potential interference.

**Lab tools** · Ubuntu Linux, GNS3, Docker, QEMU/KVM, Python, Git, Wireshark and tcpdump
