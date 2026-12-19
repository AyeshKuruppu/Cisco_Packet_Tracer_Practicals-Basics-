# Cisco Packet Tracer – VLAN Configuration (Practical 02)

## 📌 Project Overview

This project demonstrates **VLAN (Virtual Local Area Network) configuration** using Cisco Packet Tracer. It involves configuring multiple VLANs across two Cisco 2960 switches and establishing communication between devices belonging to the same VLAN.

## 🎯 Objectives

- Create and configure VLAN 20 and VLAN 30.
- Assign switch ports to the appropriate VLANs.
- Configure a trunk connection between two switches.
- Test connectivity between PCs within the same VLAN.
- Verify that PCs belonging to different VLANs cannot communicate.
- Establish communication between PC0 and PC4 through two switches.

## 🖥️ Network Topology
<img width="1078" height="577" alt="Screenshot 2026-12-16 190620" src="https://github.com/user-attachments/assets/96468613-aa03-4b7a-9e32-f1a569dca3c8" />

**Devices Used:**
- 2 × Cisco 2960-24TT Switches
- 5 × PCs
- Cisco Packet Tracer

## 🌐 VLAN Configuration

| VLAN ID | VLAN Name | Network Address |
|---|---|---|
| 20 | VL20 | 192.168.20.0/24 |
| 30 | VL30 | 192.168.30.0/24 |

## 📋 IP Address Configuration

### VLAN 20

| PC | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.20.1 | 255.255.255.0 |
| PC3 | 192.168.20.2 | 255.255.255.0 |
| PC4 | 192.168.20.3 | 255.255.255.0 |

### VLAN 30

| PC | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.30.1 | 255.255.255.0 |
| PC2 | 192.168.30.2 | 255.255.255.0 |

## ⚙️ Configuration Tasks

1. Create VLAN 20 and VLAN 30 on both switches.
2. Assign the appropriate access ports to each VLAN.
3. Configure the connection between Switch0 and Switch1 as a trunk port.
4. Allow the required VLANs across the trunk connection.
5. Assign static IP addresses to all PCs.
6. Test network connectivity using the `ping` command.

## 🧪 Expected Results

| Test | Expected Result |
|---|---|
| PC0 → PC3 | Successful |
| PC0 → PC4 | Successful |
| PC1 → PC2 | Successful |
| PC0 → PC1 | Unsuccessful |
| PC2 → PC3 | Unsuccessful |

**Important:** Communication between PC0 and PC4 must be successful even though they are connected to different switches, because both belong to VLAN 20.

## 🔍 Verification Commands

```bash
show vlan brief
show interfaces trunk
show running-config
```

Test connectivity using:

```bash
ping 192.168.20.2
ping 192.168.20.3
ping 192.168.30.2
```

## 🛠️ Technologies Used

- Cisco Packet Tracer
- VLAN Configuration
- Access Ports
- Trunk Ports
- IEEE 802.1Q
- Basic Network Troubleshooting

## 📚 Learning Outcomes

- Understanding VLAN segmentation.
- Configuring access and trunk ports.
- Understanding communication within the same VLAN.
- Understanding VLAN isolation.
- Configuring VLANs across multiple switches.

---

**Project Type:** Networking Practical  
**Tool:** Cisco Packet Tracer  
**Topic:** VLAN Configuration and Inter-Switch Communication
