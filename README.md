# 🌐 Small-Office Network Design (Cisco Packet Tracer)

## 📌 Overview  
This project simulates a small-scale enterprise network designed to reinforce core networking concepts that translate directly into cloud environments. The network is segmented into multiple subnets connected through a central router, enabling controlled communication between different parts of the infrastructure.

---

## 🧱 Network Topology  

![Topology](Topology.png)

- 1 Router (Layer 3 routing between networks)  
- 2 Switches (Layer 2 connectivity)  
- 4 End Devices (PCs across two subnets)  

### Network Design:
- Subnet 1: `192.168.1.0/24`  
- Subnet 2: `192.168.2.0/24`  

Each subnet represents a separate network segment, similar to departments in an enterprise environment.

---

## ⚙️ Configuration Highlights  

### Routing  
- Configured router interfaces (`Gig0/0`, `Gig0/1`)  
- Enabled interfaces using `no shutdown`  
- Established communication between subnets  

![Router Interfaces](Config-Router0.png)

---

### IP Addressing  
- Static IP assignment for all devices  
- Default gateways configured per subnet  

**Left Network Example**

![PC0 Config](PC0.png)

**Right Network Example**

![PC2 Config](PC2.png)

---

### Connectivity  

Devices communicate:
- Locally via switches  
- Across networks via the router  

---

## 🧪 Testing & Validation  

Connectivity was verified using ICMP (ping):

- Same subnet communication ✅  
- Cross-subnet communication via router ✅  

![Cross Network Ping](ping-cross-network.png)

---

## 🔍 Troubleshooting  

During setup, several issues were encountered and resolved:

- Incorrect IP addressing  
- Missing default gateway  
- Disabled router interfaces  

Each issue was diagnosed and corrected to restore full connectivity.

---

## 🧠 Key Concepts Demonstrated  

- Subnetting  
- Layer 2 vs Layer 3 communication  
- Routing between networks  
- Interface configuration  
- Network troubleshooting  

---

## ☁️ Relevance to Cloud Networking  

This project mirrors foundational cloud networking concepts, including:  

- VPC and subnet design  
- Route tables  
- Traffic flow between network segments  
- Real-world troubleshooting workflows  

---
