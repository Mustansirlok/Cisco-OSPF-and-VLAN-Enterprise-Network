# Cisco OSPF and VLAN Enterprise Network

## Project Overview

This project demonstrates the implementation of VLAN segmentation, inter-VLAN communication, and OSPF dynamic routing in a multi-site enterprise network using Cisco Packet Tracer.

The network was designed to simulate a real-world enterprise infrastructure where multiple VLANs are configured across different sites and connected using OSPF routing for dynamic route exchange and end-to-end communication.

The project combines Layer 2 switching, Layer 3 switching, VLAN management, and dynamic routing concepts commonly used in enterprise environments.

---

## Technologies and Concepts Used

- Cisco Packet Tracer
- VLAN Configuration
- Inter-VLAN Routing
- Layer 3 Switching
- OSPF Dynamic Routing
- Switch Virtual Interfaces (SVIs)
- Multi-Site Connectivity
- Cisco IOS CLI
- Enterprise Network Design
- Network Verification and Troubleshooting

---

## Network Topology

The topology consists of:

- Multiple VLAN-based LAN segments
- Cisco Routers
- Layer 3 Switches
- End Devices (PCs, Laptops, Servers)
- OSPF-enabled routed links between sites

### Configured VLANs

| VLAN ID | Department  | Network Address |
|----------|-------------|----------------|
| VLAN 10 | IT | 192.168.10.0/24 |
| VLAN 20 | Sales | 192.168.20.0/24 |
| VLAN 30 | Marketing | 192.168.30.0/24 |

---

## Network Features

### VLAN Segmentation
Configured VLANs to logically separate departments and improve network organization, security, and traffic management.

### Inter-VLAN Routing
Implemented Layer 3 switching using Switch Virtual Interfaces (SVIs) to enable communication between VLANs.

### OSPF Dynamic Routing
Configured OSPF routing between sites to dynamically advertise and learn remote network routes.

### Multi-Site Connectivity
Established communication between devices located on different VLANs and remote network locations.

### Router and Switch Configuration
Configured router interfaces, switch ports, VLAN assignments, and Layer 3 interfaces according to the provided topology.

### End-to-End Connectivity
Verified successful communication between devices across multiple VLANs and routed networks.

---

## Verification and Testing

The following verifications were successfully completed:

- VLAN configuration verification
- SVI interface verification
- OSPF configuration verification
- OSPF neighbor adjacency verification
- Dynamic route learning verification
- Routing table analysis
- Successful end-to-end connectivity testing

---

## Verification Commands Used

```bash
show vlan brief
show ip interface brief
show running-config
show ip route
show ip ospf neighbor
show ip protocols
ping [destination-ip]
```

---

## Project Structure

```text
Cisco-OSPF-and-VLAN-Enterprise-Network/

├── README.md
├── ospf-vlan-network.pkt
├── topology.png

└── screenshots/
    ├── topology.png
    ├── vlan-config.png
    ├── svi-interfaces.png
    ├── ospf-config.png
    ├── ospf-routing-table.png
    ├── ospf-neighbors.png
    ├── ip-protocols.png
    └── end-to-end-ping.png
```

---

## Skills Demonstrated

- VLAN implementation and management
- Inter-VLAN routing using SVIs
- OSPF dynamic routing implementation
- Layer 3 switching
- Enterprise network segmentation
- Cisco CLI configuration
- Network troubleshooting and verification
- Multi-site enterprise networking concepts

---

## Screenshots Included

### VLAN Configuration
Displays VLAN creation and port assignments.

### SVI Interface Verification
Shows Layer 3 VLAN interfaces and assigned IP addresses.

### OSPF Configuration
Displays OSPF routing configuration and advertised networks.

### OSPF Neighbor Relationships
Verifies successful OSPF adjacency formation between routers.

### Routing Table Verification
Shows dynamically learned OSPF routes marked with `O`.

### End-to-End Connectivity Testing
Demonstrates successful communication between VLANs and remote sites.

---

## Author

Mustansir Lokhandwala
