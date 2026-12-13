# Multi-Campus University Network

A personal networking lab built in Cisco Packet Tracer to design, configure and troubleshoot a simulated university network connecting London, Manchester and Birmingham. The project demonstrates VLAN segmentation, inter-VLAN routing, DHCP, DNS, access control and dynamic routing with redundant WAN links.

## Architecture

- Three Cisco 2911 routers and three Cisco 2960 switches
- Nine client PCs and one central DNS/HTTP server
- Router-on-a-stick with IEEE 802.1Q trunks
- Single-area OSPF (area 0) across a triangular WAN topology
- Extended ACL restricting the London guest VLAN from routed access to internal 10.0.0.0/8 networks, with exceptions for DHCP and gateway ICMP echo

![Labelled three-campus network topology](Screenshots/27_Labelled_Network_Topology.png)

[Unlabelled topology](Screenshots/26_Final_Network_Topology.png)

## IP addressing

The campus address allocations are 10.10.0.0/16 (London), 10.20.0.0/16 (Manchester), and 10.30.0.0/16 (Birmingham). Individual LANs are /24 networks.

| Site | VLAN | Purpose | Subnet | Gateway |
|---|---:|---|---|---|
| London | 10 | IT | 10.10.10.0/24 | 10.10.10.1 |
| London | 20 | Staff | 10.10.20.0/24 | 10.10.20.1 |
| London | 30 | Students | 10.10.30.0/24 | 10.10.30.1 |
| London | 40 | Guest | 10.10.40.0/24 | 10.10.40.1 |
| London | 50 | Servers | 10.10.50.0/24 | 10.10.50.1 |
| London | 99 | Reserved management VLAN | 10.10.99.0/24 | 10.10.99.1 |
| Manchester | 20 | Staff | 10.20.20.0/24 | 10.20.20.1 |
| Manchester | 30 | Students | 10.20.30.0/24 | 10.20.30.1 |
| Birmingham | 20 | Staff | 10.30.20.0/24 | 10.30.20.1 |
| Birmingham | 30 | Students | 10.30.30.0/24 | 10.30.30.1 |

### WAN links

| Link | Subnet | Endpoint A | Endpoint B |
|---|---|---|---|
| London–Manchester | 10.255.0.0/30 | LON G0/1: 10.255.0.1 | MAN G0/1: 10.255.0.2 |
| London–Birmingham | 10.255.0.4/30 | LON G0/2: 10.255.0.5 | BIR G0/1: 10.255.0.6 |
| Manchester–Birmingham | 10.255.0.8/30 | MAN G0/2: 10.255.0.9 | BIR G0/2: 10.255.0.10 |

### OSPF and central services

| Router | Router ID |
|---|---|
| LON-R1 | 1.1.1.1 |
| MAN-R1 | 2.2.2.2 |
| BIR-R1 | 3.3.3.3 |

OSPF LAN interfaces are passive; WAN interfaces form neighbour relationships. The London server uses static IP address `10.10.50.10` and hosts `http://intranet.university.test`. Authorised client DHCP pools advertise this DNS server.

## Testing and validation

Local inter-VLAN connectivity, DHCP assignments, DNS resolution, HTTP access and cross-campus connectivity were tested. London guest ACL counters confirmed permitted gateway echo requests and denied internal traffic.

### WAN failure and recovery

The direct London–Manchester WAN link was administratively disabled on London G0/1. OSPF selected the alternate route through Birmingham. The link was then restored and the original path returned.

| Test | Observed result |
|---|---|
| Before failure | Manchester → London → server (3 traceroute hops) |
| During failure, after convergence | Manchester → Birmingham → London → server (4 hops) |
| Manchester routing table during failure | OSPF route to 10.10.50.0/24 via 10.255.0.10, metric 3 |
| Ping after failover | 4/4 replies, 0% loss in the recorded test |
| After recovery | Original 3-hop path restored; 4/4 replies |

Evidence: [Baseline traceroute](Screenshots/20_Traceroute_Before_Failure.png) · [WAN link down](Screenshots/21_WAN_Link_Down.png) · [Failover traceroute](Screenshots/22_Traceroute_After_Failover.png) · [OSPF routing table](Screenshots/23_OSPF_Routing_After_Failover.png) · [Intranet display](Screenshots/24_Intranet_During_Outage.png) · [Recovery traceroute](Screenshots/25_Traceroute_After_Recovery.png)

## Troubleshooting

During the Manchester build, the staff PC initially failed to obtain a DHCP lease and displayed an APIPA address. Interface status, VLAN membership, trunk state, router interfaces and DHCP bindings were checked. Incorrect access-port cabling was corrected, and DHCP was enabled on the student PC. Subsequent connectivity tests succeeded.

## Scope and limitations

This is a simulated personal lab, not a production university deployment. The WAN failover test demonstrates recovery after OSPF convergence; convergence time and uninterrupted availability were not measured. Public internet access, firewall/NAT, switch management access and hardware-level redundancy are outside the validated scope. The guest VLAN ACL does not provide same-VLAN client isolation or a stateful firewall.

## Project files

- `Multi-Campus-University-Network.pkt` — the Packet Tracer lab.
- [Configurations](Configurations/) — Cisco IOS configuration exports for all six network devices.
- [Screenshots](Screenshots/) — topology and failover test evidence.

## Skills demonstrated

Cisco IOS CLI · IPv4 subnetting · VLANs · 802.1Q trunking · DHCP · DNS · HTTP · extended ACLs · OSPF · routing tables · network troubleshooting · failover and recovery testing
