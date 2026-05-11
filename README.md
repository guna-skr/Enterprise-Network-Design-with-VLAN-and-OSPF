# Enterprise Network Design with VLAN and OSPF




## 📖 Project Overview

This project simulates an **enterprise campus network** in Cisco Packet Tracer.  
It demonstrates practical networking concepts, including:

- Hierarchical enterprise network design
- Department-wise VLAN segmentation
- Inter-VLAN routing using multilayer switches
- OSPF dynamic routing
- DHCP relay and automatic IP addressing
- SSH remote management
- PAT (NAT overload)
- Port security on the Finance department
- Unused VLAN handling for inactive ports

The topology represents a **multi-department enterprise** with structured connectivity across the network layers.

---

## 🏗 Network Architecture

The network is composed of:

| Layer / Device Type | Function |
|---|---|
| Core Layer | Backbone routing, OSPF, SSH, and PAT/NAT |
| Distribution Layer | Aggregates traffic and forwards it toward the core |
| Access Layer | Connects end devices such as PCs, laptops, printers, and servers |
| ISP Connectivity | Simulates external network access and redundancy |
| Server Room | Hosts internal services and dedicated server devices |

**Network Features:**

- VLAN-based segmentation by department
- Inter-VLAN routing with multilayer switches
- OSPF Process 10 for dynamic route exchange
- DHCP relay using helper addresses
- SSH access on routers and multilayer switches
- PAT (NAT overload) for external connectivity
- Port security on Finance switch ports
- VLAN 99 used for unused switch ports

---

## 🌐 VLAN Structure & IP Addresses

| VLAN ID | Department | Subnet | Default Gateway |
|---|---|---|---|
| 10 | Sales & Marketing | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Human Resource & Logistics | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance & Accounts | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Administration & Public Relations | 192.168.40.0/24 | 192.168.40.1 |
| 50 | ICT | 192.168.50.0/24 | 192.168.50.1 |
| 60 | Server Room | 192.168.60.0/24 | 192.168.60.1 |
| 99 | Unused VLAN | Reserved | N/A |

> **Note:** VLAN 99 is used for unused switch ports to keep the access layer clean and organized.

---

## 🔁 Routing Protocol

Dynamic routing is configured using:

- **OSPF** (Open Shortest Path First)
- **Process ID:** 10
- Routing is exchanged dynamically across routers and multilayer switches to ensure full connectivity across the enterprise topology.

---

## 📡 Inter-VLAN Routing

Implemented using **multilayer switching**:

- VLAN interfaces configured on multilayer switches
- Inter-VLAN routing enabled at Layer 3
- Trunk links used between access switches and multilayer switches
- Each VLAN has its own subnet and default gateway
- DHCP relay configured with helper addresses for client VLANs

---

## 🖥 DHCP Configuration

Each VLAN uses DHCP-based addressing for host devices:

- Router or server-side DHCP services provide IP assignment
- Default gateway is assigned automatically
- DNS server configured as **8.8.8.8**
- Reduces manual configuration errors
- Supports easy expansion of client devices

---

## 🔐 Security Configuration

Basic security measures applied to Cisco devices:

| Device Type | Security Feature |
|---|---|
| Router / Switch | Hostname configured |
| Router / Switch | Enable secret password set |
| Router / Switch | Console password protection |
| Router / Switch | Service password encryption enabled |
| Router / Switch | SSH remote access enabled |

> These configurations help protect access to Cisco IOS devices from unauthorized users.

---

## 📂 Device Summary

### Routers

| Router Name | Connected VLANs | WAN Links |
|---|---|---|
| Core Router 1 | Core connectivity and NAT/PAT | Enterprise backbone links |
| Core Router 2 | Core connectivity and NAT/PAT | Enterprise backbone links |
| ISP Router 1 | External connectivity | ISP-side links |
| ISP Router 2 | External connectivity | ISP-side links |

### Switches

| Switch Name | Connected VLANs | Special Config |
|---|---|---|
| Access Switches | Department VLANs | Trunk and access ports |
| Multilayer Switches | VLAN 10 to 60 | Inter-VLAN routing and SSH |

---

## 🛠 Technologies Used

- VLAN Segmentation  
- Inter-VLAN Routing  
- OSPF Dynamic Routing  
- DHCP Relay  
- PAT (NAT Overload)  
- 802.1Q Trunking  
- SSH Remote Management  
- Port Security  
- Cisco Packet Tracer  

---

## 🎯 Project Objectives

- Implement scalable VLAN segmentation within an enterprise design
- Enable inter-VLAN communication using multilayer switching
- Automate IP addressing using DHCP
- Ensure dynamic routing using OSPF
- Provide secure remote administration using SSH
- Simulate a realistic enterprise-level network in Cisco Packet Tracer

---

## 📸 Topology Diagram

<p align="center">
  <img src="network-topology.png" alt="Enterprise Network Topology" width="850">
</p>

---

## 🚀 Author

**GUNASEKAR R.**  


---

## 📂 Files Included

- `Enterprise Network Design with VLAN and OSPF.pkt` → Cisco Packet Tracer file  
- `network-topology.png` → Topology diagram  
- `Configurations/` → Router and switch configurations as `.txt`  
- `README.md` → Project documentation
