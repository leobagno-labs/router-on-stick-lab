# Router-on-a-Stick Lab - Technical Overview

**Author:** Leonardo Bagno  
**Purpose:** Deemonstrate inter-VLAN routing using a single router interface with sub-interfaces  
**Environment:** Cisco Packet Tracer  

---

## Network Design

### Topology
```
ISP-Router (203.0.113.1) 
    ↓ WAN /30
R1-Main (203.0.113.2)
    ↓ 802.1Q Trunk
SW1 (10.10.30.10)
    ↓ Access Ports
PCs in VLANs 10, 20, 30
```

### IP Addressing

| Network        | Purpose               | Gateway    | DHCP Range |
| -------------- | --------------------- | ---------- | ---------- |
| 203.0.113.0/30 | WAN Link              | N/A        | N/A        |
| 10.10.10.0/24  | VLAN 10 - Sales       | 10.10.10.1 | .11-.254   |
| 10.10.20.0/24  | VLAN 20 - Engineering | 10.10.20.1 | .11-.254   |
| 10.10.30.0/24  | VLAN 30 - Management  | 10.10.30.1 | .11-.254   |

### VLAN Allocation

| VLAN ID | Name                    | Ports      | Purpose                            |
| ------- | ----------------------- | ---------- | ---------------------------------- |
| 10      | SALES-BETTING           | Fa0/1-12   | Customer-facing team               |
| 20      | ENGINEERING-DEVELOPMENT | Fa0/13-20  | Technical staff                    |
| 30      | NETWORK-MANAGEMENT      | Fa0/21-24  | IT/Admin staff                     |
| 99      | NATIVE-UNUSED           | Trunk only | Security (VLAN hopping prevention) |

---

## Key Technologies

### Router-on-a-Stick
- **What:** Single router interface with sub-interfaces for each VLAN
- **Why:** Cost-effective inter-VLAN routing for small networks
- **How:** 802.1Q VLAN tagging on trunk link

**Physical trunk:** No IP address (Layer 2 transport only)  
**Sub-interfaces:** One per VLAN with gateway IP  
**Encapsulation:** dot1Q tagging identifies VLAN traffic  

### NAT/PAT
- **Purpose:** Allow internal hosts (private IPs) to access Internet
- **Type:** PAT (Port Address Translation) with overload
- **Translation:** Multiple internal IPs → Single public IP (203.0.113.2)
- **Method:** Different port numbers distinguish connections

### DHCP
- **Service:** Router provides IP addresses to all VLANs
- **Pools:** Separate pool per VLAN
- **Reserved:** .1-.10 excluded (gateway + static assignments)
- **DNS:** 8.8.8.8 (Google DNS)

### Security
- **Native VLAN 99:** Prevents VLAN hopping attacks
- **PortFast:** Fast convergence on access ports (PCs only)
- **BPDUguard:** Protects against accidental switch connections
- **Password encryption:** All passwords hashed (Type 5 MD5)
- **SSH:** Secure remote access (VTY lines)

---

## Configuration Highlights

### Router Sub-Interface Example
```cisco
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10          
 ip address 10.10.10.1 255.255.255.0
 ip nat inside
```

### Switch Trunk Configuration
```cisco
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
 switchport trunk native vlan 99 

### Switch Access Port Configuration
```cisco
interface range FastEthernet0/1-12
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast           
 spanning-tree bpduguard enable   
```

---

## Design Decisions

### Why /30 for WAN?
Point-to-point links only need 2 usable IPs. /30 provides exactly this (4 total: network, 2 usable, broadcast). More efficient than /24.

### Why 10.x Instead of 192.168.x?
- Professional appearance (enterprise scale)
- Allows summarization (10.10.0.0/16 covers all VLANs)
- Matches AWS/Meta/Google practices

### Why Native VLAN 99?
Changed from default (VLAN 1) and left unused. Prevents VLAN hopping attacks where untagged traffic could access wrong VLAN.

### Port Allocation Strategy
Based on typical company structure:
- Sales (12 ports) - Largest team, customer-facing
- Engineering (8 ports) - Technical staff
- Management (4 ports) - IT/Admin, smallest team

---

## Testing & Verification

### Connectivity Tests
```
PC → Gateway: ping 10.10.10.1
PC → Other VLAN: ping 10.10.20.100
PC → Internet: ping 8.8.8.8
Full path: tracert 8.8.8.8
```

### Verification Commands
```cisco
show ip interface brief     # Interface status
show vlan brief             # VLAN assignments
show ip route               # Routing table
show ip dhcp binding        # DHCP leases
show ip nat translations    # NAT table
```

---

## Limitations & Trade-offs

### Single Point of Failure
- Router fails → Complete network outage
- No automatic failover
- Manual intervention required

**Production Alternative:** Layer 3 switches with HSRP (sub-second failover)

### Performance Bottleneck
- All inter-VLAN traffic through one interface
- Router CPU-based routing (not wire-speed)
- Limited to 1 Gbps interface capacity

**Production Alternative:** Layer 3 switch with ASIC routing (480+ Gbps)

### No Link Redundancy
- Single cable between router and switch
- Cable/port failure = total outage

**Production Alternative:** EtherChannel (multiple bundled links)

### Scalability
- Practical limit ~20-30 VLANs
- Performance degrades with each VLAN added

**Production Alternative:** Hierarchical design with multiple Layer 3 switches

---

## Learning Outcomes

### Technical Skills Demonstrated
- Inter-VLAN routing configuration
- 802.1Q trunk implementation
- NAT/PAT configuration
- DHCP server setup
- Spanning Tree Protocol (PortFast, BPDUguard)
- Security hardening (passwords, SSH, native VLAN)

### Concepts Understood
- Why physical trunk has no IP address
- How VLAN tagging works (802.1Q)
- NAT translation process
- DHCP DORA process
- Router-on-stick architecture and limitations
- Production alternatives for redundancy

---

## Repository Structure
```
router-on-stick-lab/
├── README.md
├── Router-on-Stick-Lab.pkt
├── configs/
│   ├── ISP-Router-config.txt
│   ├── R1-Main-config.txt
│   └── SW1-config.txt
└── diagrams/
    └── network-topology.png
```

---

## Resources
- **CCNA Study:** Official Cert Guide (Wendell Odom)
- **Reference:** Cisco IOS documentation
- **Lab Environment:** Cisco Packet Tracer 8.2+

---



## Author
**Leonardo Bagno**  
Network Engineer & Infrastructure  

**Last Updated:** January 2026

