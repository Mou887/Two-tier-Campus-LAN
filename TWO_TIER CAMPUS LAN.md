**CAMPUS LAN NETWORK  
**VLAN Segmentation • VLSM • Inter-VLAN Routing • HSRP • DHCP • Layer 2 Security

Cisco Packet Tracer Practical Project | Technical Design & Configuration Notes

A structured, interview-oriented explanation of the design, addressing plan, configuration, operation, verification, and security features documented in the original notes.

# 1. Project Overview

This project models a segmented campus LAN with separate networks for Students, Faculty, Administration, and infrastructure Management. Multilayer distribution switches DSW1 and DSW2 provide Layer 3 interfaces and inter-VLAN routing. HSRP supplies a redundant virtual default gateway per VLAN, while DSW1 provides DHCP services for the three client VLANs. Access-switch uplinks carry the required VLANs and are configured as trusted paths for DHCP Snooping and Dynamic ARP Inspection (DAI).

The design demonstrates core CCNA concepts in a single lab: VLANs and broadcast-domain segmentation, VLSM subnetting, SVIs, default-gateway behavior, inter-VLAN routing, first-hop redundancy, DHCP address allocation, and Layer 2 security controls.

## Project goals

- Segment campus users and infrastructure into separate Layer 2 broadcast domains.
- Allocate subnet sizes according to the intended host capacity of each VLAN.
- Enable routing between VLAN subnets using multilayer-switch SVIs.
- Provide gateway redundancy using HSRP on DSW1 and DSW2.
- Automate client IPv4 configuration for VLANs 10, 20, and 30 using DHCP.
- Protect client VLANs against rogue DHCP servers and ARP spoofing using DHCP Snooping and DAI.
- Verify normal operation and demonstrate HSRP failover and recovery.

# 2. Network Segmentation and VLAN Plan

A VLAN is a logical Layer 2 network and creates a separate broadcast domain. VLAN membership limits Layer 2 broadcast forwarding to the relevant VLAN. This reduces unnecessary broadcast propagation, improves organization, and provides a foundation for policy enforcement. VLAN separation alone does not prevent inter-VLAN communication: Layer 3 routing can connect VLANs, while ACLs or firewalls can restrict that traffic.

| **VLAN ID** | **VLAN Name**  | **Intended Use**                                                     |
| ----------- | -------------- | -------------------------------------------------------------------- |
| 10          | Students       | Student computers, labs, and learning resources                      |
| 20          | Faculty        | Faculty computers and academic systems                               |
| 30          | Administration | Administrative devices and systems that may handle sensitive records |
| 99          | Management     | Management and monitoring of network infrastructure                  |

VLAN IDs are identifiers; their names and purposes are assigned by the network designer. A typical design maps one IPv4 subnet to each VLAN, which makes the Layer 2 broadcast domain and Layer 3 network correspond cleanly.

# 3. IPv4 Addressing and VLSM Plan

Variable Length Subnet Masking (VLSM) allows subnet sizes to be selected according to the anticipated endpoint count instead of assigning every VLAN an identical mask. The current lab uses a larger subnet for Students, a smaller subnet for Faculty, a compact subnet for Administration, and a /24 Management subnet.

| **VLAN** | **Department** | **Network/CIDR** | **Mask**        | **First Host** | **Last Host** | **Broadcast** | **Usable Hosts** |
| -------- | -------------- | ---------------- | --------------- | -------------- | ------------- | ------------- | ---------------- |
| 10       | Students       | 192.168.1.0/25   | 255.255.255.128 | 192.168.1.1    | 192.168.1.126 | 192.168.1.127 | 126              |
| 20       | Faculty        | 192.168.1.128/26 | 255.255.255.192 | 192.168.1.129  | 192.168.1.190 | 192.168.1.191 | 62               |
| 30       | Administration | 192.168.1.192/28 | 255.255.255.240 | 192.168.1.193  | 192.168.1.206 | 192.168.1.207 | 14               |
| 99       | Management     | 192.168.0.0/24   | 255.255.255.0   | 192.168.0.1    | 192.168.0.254 | 192.168.0.255 | 254              |

## Subnet-size rationale

- VLAN 10 /25: 7 host bits produce 128 total addresses; subtract network and broadcast addresses for 126 usable hosts.
- VLAN 20 /26: 6 host bits produce 64 total addresses and 62 usable hosts.
- VLAN 30 /28: 4 host bits produce 16 total addresses and 14 usable hosts.
- VLAN 99 /24: 8 host bits produce 256 total addresses and 254 usable hosts. This is valid for the lab, though a production management subnet should be sized to actual infrastructure needs.

Although the Student and Faculty addresses both begin with 192.168.1, their different masks place them in different IP networks. For example, 192.168.1.10/25 belongs to 192.168.1.0/25, while 192.168.1.140/26 belongs to 192.168.1.128/26. Communication between them requires Layer 3 routing.

# 4. SVIs and Inter-VLAN Routing

An SVI (Switched Virtual Interface) is a logical Layer 3 interface associated with a VLAN on a multilayer switch. Unlike FastEthernet or GigabitEthernet ports, it is not a physical interface. An SVI provides the switch with a Layer 3 presence in that VLAN and can serve as a routing interface or management address.

| **VLAN** | **DSW1 SVI**     | **DSW2 SVI**     | **Subnet**       |
| -------- | ---------------- | ---------------- | ---------------- |
| 10       | 192.168.1.2/25   | 192.168.1.3/25   | 192.168.1.0/25   |
| 20       | 192.168.1.130/26 | 192.168.1.131/26 | 192.168.1.128/26 |
| 30       | 192.168.1.194/28 | 192.168.1.195/28 | 192.168.1.192/28 |
| 99       | 192.168.0.254/24 | 192.168.0.253/24 | 192.168.0.0/24   |

When a host sends traffic to an address in its own subnet, it resolves the destination's MAC address with ARP and communicates within its VLAN. When the destination is in another subnet, the host sends the packet to its configured default gateway. The multilayer switch then consults its routing table and forwards the packet into the destination VLAN.

For inter-VLAN routing on a multilayer switch, verify that the required VLANs exist, their SVIs are operational, Layer 2 connectivity carries those VLANs, and \`ip routing\` is enabled where supported and required by the device configuration.

# 5. HSRP Gateway Redundancy

HSRP (Hot Standby Router Protocol) is a Cisco First Hop Redundancy Protocol. It allows two Layer 3 devices to present a shared virtual IP address as the hosts' default gateway. One switch is Active and forwards traffic for the virtual gateway; another is Standby and is prepared to take over if the Active device becomes unavailable. Hosts continue using the same virtual gateway during a failover.

| **VLAN** | **HSRP Group** | **Virtual Gateway** | **DSW1 Priority** | **DSW1 Preempt** |
| -------- | -------------- | ------------------- | ----------------- | ---------------- |
| 10       | 10             | 192.168.1.126       | 110               | Enabled          |
| 20       | 20             | 192.168.1.190       | 110               | Enabled          |
| 30       | 30             | 192.168.1.206       | 110               | Enabled          |
| 99       | 0              | 192.168.0.252       | 110               | Enabled          |

DSW1 is configured with priority 110, while DSW2 uses the default priority 100. DSW1 is therefore the preferred Active switch for each group when both are operational and the election conditions are met. The group number does not have to match the VLAN ID; matching them in VLANs 10, 20, and 30 is a convenient convention. VLAN 99 uses group 0, which is also valid.

## HSRP command meaning

| **Command**                            | **Meaning**                                                                            |
| -------------------------------------- | -------------------------------------------------------------------------------------- |
| interface Vlan10                       | Enters SVI configuration for VLAN 10.                                                  |
| ip address 192.168.1.2 255.255.255.128 | Assigns DSW1's individual SVI address.                                                 |
| standby 10 ip 192.168.1.126            | Joins HSRP group 10 and defines its shared virtual gateway.                            |
| standby 10 priority 110                | Sets DSW1's HSRP priority above the default 100.                                       |
| standby 10 preempt                     | Allows the higher-priority DSW1 to reclaim Active status after recovery.               |
| mac-address 0060.5c37.5c01             | Manually assigns a MAC address to the SVI; not required for normal SVI/HSRP operation. |

The manually assigned SVI MAC addresses in the lab are unique per switch and VLAN. They are not necessary in a typical deployment; using the platform-assigned interface MAC is usually the default practice unless there is a specific reason to set one.

## DSW1 HSRP configuration

```
interface Vlan10
 mac-address 0060.5c37.5c01
 ip address 192.168.1.2 255.255.255.128
 standby 10 ip 192.168.1.126
 standby 10 priority 110
 standby 10 preempt
!
interface Vlan20
 mac-address 0060.5c37.5c02
 ip address 192.168.1.130 255.255.255.192
 standby 20 ip 192.168.1.190
 standby 20 priority 110
 standby 20 preempt
!
interface Vlan30
 mac-address 0060.5c37.5c03
 ip address 192.168.1.194 255.255.255.240
 standby 30 ip 192.168.1.206
 standby 30 priority 110
 standby 30 preempt
!
interface Vlan99
 mac-address 0060.5c37.5c04
 ip address 192.168.0.254 255.255.255.0
 standby 0 ip 192.168.0.252
 standby 0 priority 110
 standby 0 preempt
```

## DSW2 HSRP configuration

```
interface Vlan10
 mac-address 00d0.581b.b901
 ip address 192.168.1.3 255.255.255.128
 standby 10 ip 192.168.1.126
!
interface Vlan20
 mac-address 00d0.581b.b902
 ip address 192.168.1.131 255.255.255.192
 standby 20 ip 192.168.1.190
!
interface Vlan30
 mac-address 00d0.581b.b903
 ip address 192.168.1.195 255.255.255.240
 standby 30 ip 192.168.1.206
!
interface Vlan99
 mac-address 00d0.581b.b904
 ip address 192.168.0.253 255.255.255.0
 standby 0 ip 192.168.0.252
 standby 0 preempt
```

DSW2's default priority is 100, so it is the intended Standby device. Its \`standby 0 preempt\` line on VLAN 99 is not needed for the current priority plan, because DSW1 has the higher priority and its own preempt command. It is not inherently incorrect, but it is unnecessary in this setup.

## HSRP failover and recovery

- Normal state: DSW1 is Active and DSW2 is Standby for each configured group; hosts use the HSRP virtual IP as their gateway.
- If DSW1 or the relevant SVI becomes unavailable, DSW2 can become Active and take over the virtual gateway.
- When DSW1 returns, its higher priority plus preempt allows it to reclaim Active status.
- HSRP convergence may cause a brief interruption; it does not guarantee zero packet loss. VLAN availability, uplinks, routing, and STP must also be functioning.

To demonstrate failover in Packet Tracer, shut down one DSW1 SVI, check \`show standby brief\` on both switches, then restore the SVI and confirm DSW1 returns to Active. Test each VLAN group separately.

```
conf t
interface vlan 10
 shutdown
end
! Verify HSRP state on both switches
show standby brief

conf t
interface vlan 10
 no shutdown
end
show standby brief
```

Disabling an access-switch uplink does not necessarily trigger HSRP failover: HSRP monitors gateway devices and configured tracked objects, not every downstream access link automatically. A tracked interface or other appropriate tracking condition can be configured when the design requires a particular failure to influence HSRP priority.

# 6. DHCP Services on DSW1

DSW1 is configured as the DHCP server for client VLANs 10, 20, and 30. DHCP supplies clients with their IPv4 address, subnet mask, default gateway, and DNS server. The DHCP pool's \`network\` statement associates the pool with the subnet, \`default-router\` supplies the gateway option, and \`dns-server\` supplies resolver information.

## DHCP exclusions

```
ip dhcp excluded-address 192.168.1.1 192.168.1.5
ip dhcp excluded-address 192.168.1.129 192.168.1.131
ip dhcp excluded-address 192.168.1.193 192.168.1.195
ip dhcp excluded-address 192.168.1.126
ip dhcp excluded-address 192.168.1.190
ip dhcp excluded-address 192.168.1.206
```

Excluded addresses are reserved for statically configured infrastructure and HSRP virtual gateways, preventing DHCP from handing those addresses to clients and causing conflicts. The first VLAN 10 range also reserves addresses .1 through .5 for infrastructure or other static use.

## DHCP pools

```
ip dhcp pool POOL1
 network 192.168.1.0 255.255.255.128
 default-router 192.168.1.126
 dns-server 8.8.8.8
!
ip dhcp pool POOL2
 network 192.168.1.128 255.255.255.192
 default-router 192.168.1.190
 dns-server 8.8.8.8
!
ip dhcp pool POOL3
 network 192.168.1.192 255.255.255.240
 default-router 192.168.1.206
 dns-server 8.8.8.8
```

| **Pool** | **VLAN** | **Subnet**       | **Gateway**   | **DNS** | **Expected DHCP Range**     |
| -------- | -------- | ---------------- | ------------- | ------- | --------------------------- |
| POOL1    | 10       | 192.168.1.0/25   | 192.168.1.126 | 8.8.8.8 | 192.168.1.6–192.168.1.125   |
| POOL2    | 20       | 192.168.1.128/26 | 192.168.1.190 | 8.8.8.8 | 192.168.1.132–192.168.1.189 |
| POOL3    | 30       | 192.168.1.192/28 | 192.168.1.206 | 8.8.8.8 | 192.168.1.196–192.168.1.205 |

These allocation ranges assume the listed exclusions and no additional reservations, leases, or exclusions. VLAN 99 currently has no DHCP pool; that is acceptable if management devices are assigned static addresses. A management DHCP pool could be added if administrator endpoints need dynamic addressing.

## DHCP server versus DHCP relay

DHCP server and DHCP relay are different functions. DSW1's local DHCP pools make it the server. Because the server has SVIs in the client VLANs, it can directly serve those locally connected networks; an \`ip helper-address\` relay is not required for this arrangement. A relay is typically needed when the DHCP server is remote or located in a different subnet from the clients.

A typical client DHCP exchange is Discover, Offer, Request, and Acknowledge (DORA). The client broadcasts to find a server; the server offers configuration; the client requests the offered lease; and the server acknowledges it.

# 7. DHCP Snooping and Dynamic ARP Inspection

DHCP Snooping is a Layer 2 security feature that helps prevent rogue DHCP servers from distributing unauthorized addressing information. It is not required for DHCP itself to function. The global command enables the feature, while the VLAN command selects which VLANs are protected.

```
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
```

VLAN 99 is not included in the documented snooping list because the notes assume management infrastructure uses static addressing. If DHCP clients are added to VLAN 99, consider enabling snooping there too.

A DHCP Snooping trusted port is allowed to receive legitimate DHCP server messages such as Offer and ACK. Client-facing ports should remain untrusted. In a dual-uplink design, both legitimate upstream paths may need to be trusted, depending on the DHCP server location and forwarding topology. Trust should be applied only to known legitimate server-facing paths.

Dynamic ARP Inspection (DAI) helps protect against ARP spoofing/poisoning by inspecting ARP messages arriving on untrusted ports and validating them against DHCP Snooping bindings or configured ARP ACLs. A DAI trusted port bypasses those checks. Correct binding information or ARP ACLs are important; otherwise valid ARP traffic can be dropped.

## Access-switch uplink example

```
interface FastEthernet0/2
 description UPLINK-TO-DSW1
 switchport trunk allowed vlan 10,20,30,99
 ip arp inspection trust
 ip dhcp snooping trust
 switchport mode trunk
```

| **Command**                               | **Purpose**                                                                                   |
| ----------------------------------------- | --------------------------------------------------------------------------------------------- |
| interface FastEthernet0/2                 | Selects the physical uplink port.                                                             |
| description UPLINK-TO-DSW1                | Adds an administrative label; does not change forwarding behavior.                            |
| switchport trunk allowed vlan 10,20,30,99 | Permits only the listed VLANs across the trunk.                                               |
| ip arp inspection trust                   | Marks the port trusted by Dynamic ARP Inspection.                                             |
| ip dhcp snooping trust                    | Marks the port trusted by DHCP Snooping.                                                      |
| switchport mode trunk                     | Forces the port to operate as a trunk carrying multiple VLANs, typically with 802.1Q tagging. |

The uplink is trusted because it leads toward the legitimate DHCP server and distribution layer. PC-facing ports should not be trusted for DHCP Snooping or DAI. Apply the same logic to the second uplink only if it is a legitimate path to the DHCP server and appropriate for the topology.

# 8. Verification and Demonstration Plan

| **Command / Test**                                             | **What it verifies**                                                              |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| show standby brief                                             | HSRP group, priority, Active/Standby roles, virtual IPs, and preempt status.      |
| show ip interface brief                                        | SVI and physical-interface status; check that required SVIs are up/up.            |
| show vlan brief                                                | VLAN existence and access-port membership.                                        |
| show running-config                                            | Review configured SVIs, HSRP, DHCP pools, snooping, and interface trust.          |
| show ip dhcp pool                                              | DHCP pool parameters and address availability.                                    |
| show ip dhcp binding                                           | Leased addresses and client bindings.                                             |
| show ip dhcp conflict                                          | Addresses detected as conflicts.                                                  |
| show ip dhcp snooping                                          | DHCP Snooping global/VLAN state and trust details, where supported.               |
| PC Desktop > IP Configuration > DHCP                           | Confirm the PC receives an address, mask, gateway, and DNS from the correct pool. |
| Ping same-subnet host                                          | Test local VLAN connectivity.                                                     |
| Ping HSRP virtual gateway                                      | Test reachability of the default gateway.                                         |
| Ping a host in another VLAN                                    | Test inter-VLAN routing, subject to any ACL policy.                               |
| Shutdown/no shutdown a DSW1 SVI and inspect show standby brief | Demonstrate HSRP failover and recovery for the corresponding group.               |

Expected HSRP normal state: DSW1 is Active and DSW2 is Standby for VLANs 10, 20, 30, and 99. The documented output shows DSW1 Active with priority 110 and DSW2 Standby with priority 100, matching the intended design.

# 10. Design Notes and Accuracy Checks

- VLAN 99 is a management subnet and currently has static infrastructure addressing; no DHCP pool or DHCP Snooping enablement is required for that use, but add them if management clients use DHCP.
- DSW1 is the DHCP server because the DHCP pools are configured on it. DHCP Snooping is a separate security control and is not needed for DHCP server operation itself.
- Ensure DHCP Snooping and DAI are enabled and configured consistently on the switches where client DHCP/ARP traffic traverses. Trust only legitimate upstream paths; leave endpoint ports untrusted.
- The access uplink example assumes Fa0/2 actually connects toward DSW1. Confirm physical port mapping and trust both legitimate redundant uplinks where the topology requires it.
- For DAI, verify DHCP Snooping binding database support/state or configure appropriate ARP ACLs, depending on platform and lab implementation.
- SVIs must be operational and their VLANs must exist and be carried on relevant trunks. HSRP depends on working VLAN connectivity and does not replace routing, STP, or link redundancy.
- Manually assigned SVI MAC addresses are optional and not required for HSRP; the original lab uses unique values for clarity.
- The subnet allocation is mathematically valid. A production network would validate expected endpoint growth, security policies, management access restrictions, and failure behavior before deployment.

# 11. Access Control Lists (ACLs)

## 11.1 Extended ACL: Student-to-Administration Policy

The extended ACL named STUDENT-POLICY is designed to prevent the Student subnet (VLAN 10, 192.168.1.0/25) from accessing the Administration subnet (VLAN 30, 192.168.1.192/28), while allowing Student hosts to reach other IP destinations. It uses source and destination matching, so it can selectively control traffic between these networks.

```
ip access-list extended STUDENT-POLICY
 deny ip 192.168.1.0 0.0.0.127 192.168.1.192 0.0.0.15
 permit ip 192.168.1.0 0.0.0.127 any
```

The first ACE denies all IP traffic sourced from the Student /25 and destined for the Administration /28. The second ACE permits Student-originated IP traffic to any other destination. The explicit permit is important because ACLs end with an implicit deny. This policy does not block Faculty or other VLANs, and it does not prevent Administration hosts from initiating traffic toward Students; it is a one-way source/destination policy unless a separate rule is applied in the reverse direction.

Apply the ACL on a Layer 3 interface where traffic from Students toward Administration is routed, typically the VLAN 10 SVI, inbound, or another appropriate routed interface/direction. The ACL is defined in the configuration but must be applied with an interface access-group command to take effect. In a redundant design, ensure the policy is present and applied consistently on both DSW1 and DSW2 where either can route traffic.

```
interface Vlan10
 ip access-group STUDENT-POLICY in
```

## 11.2 Standard ACL 10: Management-Subnet Restriction

```
access-list 10 permit 192.168.0.0 0.0.0.255
access-list 10 deny any
```

ACL 10 permits source addresses from the Management subnet 192.168.0.0/24 and denies all other sources. When applied as an inbound access-class on VTY lines, it restricts remote device-management sessions to hosts in VLAN 99. The ACL itself only defines the match; the line configuration is what attaches the policy to remote terminal access.

```
line vty 0 15
 access-class 10 in
 transport input ssh
```

Apply this restriction on every device whose VTY access should be limited, such as both distribution switches and the edge router if remote management is intended there. Verify the platform supports the specified VTY range and SSH configuration. The ACL is a management-plane restriction, not a general inter-VLAN traffic filter.

# 12. Enterprise Edge Router R1: Routing and NAT/PAT

R1 acts as the enterprise edge router between the campus multilayer switches and the simulated ISP. Its two campus-facing links are configured as NAT inside interfaces, while its ISP-facing link is configured as NAT outside. OSPF process 10 advertises the two point-to-point campus links in Area 0, and a static default route points toward the ISP. The default-information originate command allows R1 to inject a default route into OSPF when the router has a default route available.

## 12.1 R1 Interface and Routing Configuration

```
interface GigabitEthernet0/0
 description TO-MLS0
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
!
interface GigabitEthernet0/1
 description TO-ISP
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
!
interface GigabitEthernet0/2
 description TO-MLS1
 ip address 10.0.0.5 255.255.255.252
 ip nat inside
!
router ospf 10
 router-id 4.4.4.4
 log-adjacency-changes
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

R1 Gi0/0 uses 10.0.0.1/30 toward MLS0/DSW1, and Gi0/2 uses 10.0.0.5/30 toward MLS1/DSW2. The /30 links provide two usable IPv4 addresses each. R1's ISP-facing Gi0/1 is 203.0.113.1/30; the ISP peer is 203.0.113.2. Interface descriptions are labels for documentation and do not change forwarding behavior.

## 12.2 NAT Overload (PAT) Configuration

```
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.0.0 0.0.0.255
!
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

ACL 1 identifies internal source addresses eligible for translation: 192.168.1.0/24, which covers the Student, Faculty, and Administration address blocks used in this project, plus the Management subnet 192.168.0.0/24. NAT overload (PAT) translates multiple internal hosts to the single outside interface address 203.0.113.1 and distinguishes concurrent sessions using transport-layer port information. The ACL is a NAT match list, not a traffic-filtering ACL; it does not by itself permit or deny packets.

The ip nat inside and ip nat outside interface designations establish the direction for NAT processing. For end-to-end Internet simulation, internal hosts need a route toward R1, R1 needs its default route toward the ISP, and the ISP-side test destination must be reachable. Useful checks include show ip nat translations, show ip nat statistics, show ip route, show ip ospf neighbor, and end-host pings to the ISP loopback.

# 13. ISP Router: Simulated External Network

The ISP router provides a directly connected external peer for R1 and a loopback address that represents a reachable Internet test destination. The loopback is 8.8.8.8/32, matching the DNS address used in the DHCP pools for this lab; here it is used as a simulated destination to test routing and NAT, not as a real public DNS service.

```
interface Loopback0
 description SIMULATED-INTERNET-DESTINATION
 ip address 8.8.8.8 255.255.255.255
!
interface GigabitEthernet0/0
 description TO-ENTERPRISE-R4
 ip address 203.0.113.2 255.255.255.252
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 no ip address
 shutdown
!
interface GigabitEthernet0/2
 no ip address
 shutdown
```

The ISP Gi0/0 address 203.0.113.2/30 is the next hop configured on R1. Loopback0 remains reachable through the ISP router's own routing table. The unused GigabitEthernet0/1 and Gi0/2 interfaces are administratively shut down and have no IP addresses.

# 14. End-to-End Traffic Flow and Validation

A Student PC first sends local-subnet traffic within VLAN 10. For a remote destination such as the ISP loopback 8.8.8.8, the PC sends the packet to the VLAN 10 HSRP virtual gateway 192.168.1.126. The active distribution switch routes it toward R1 using the routed campus links and OSPF-learned/default routing. R1 matches the internal source against NAT ACL 1, translates the source using PAT to its outside interface address 203.0.113.1, and forwards the packet to the ISP next hop 203.0.113.2. The ISP router delivers it to Loopback0. Return traffic is translated back by R1 using the NAT state and routed to the campus host.

Test the policy and connectivity separately: confirm a Student host cannot reach an Administration host when STUDENT-POLICY is applied, while allowed Student destinations still work; verify a Management host can SSH to permitted network devices and a non-Management source is denied by ACL 10; check R1 OSPF neighbors and route table; and test NAT translations after a client pings 8.8.8.8. ACL behavior depends on where the ACL is applied, so document and verify the interface and direction rather than only checking that the ACL exists in the running configuration.

## 14.1 NAT/PAT Verification: Successful Packet Tracer Test

NAT was verified by generating ICMP traffic from the campus PC at 192.168.1.8 to the simulated external destination 8.8.8.8. The R1 translation table showed the inside-local host address translated to the outside interface address 203.0.113.1. This demonstrates dynamic NAT overload (PAT) for the client traffic.

Observed translation entries (representative output):

```
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.1:1     192.168.1.8:1      8.8.8.8:1          8.8.8.8:1
icmp 203.0.113.1:2     192.168.1.8:2      8.8.8.8:2          8.8.8.8:2
icmp 203.0.113.1:3     192.168.1.8:3      8.8.8.8:3          8.8.8.8:3
icmp 203.0.113.1:4     192.168.1.8:4      8.8.8.8:4          8.8.8.8:4
```

The accompanying NAT statistics reported 4 dynamic translations (4 extended), with R1 Gi0/1 as the outside interface and Gi0/0 and Gi0/2 as inside interfaces. Hits and misses are activity counters and can vary between runs; they are not required to equal the number of displayed entries. A zero-translation table before generating client traffic is normal.

Verification procedure: from the campus PC, ping 8.8.8.8; then on R1 run show ip nat translations and show ip nat statistics. The PC-originated traffic is the important test—pinging the destination from R1 itself does not demonstrate inside-to-outside PAT.