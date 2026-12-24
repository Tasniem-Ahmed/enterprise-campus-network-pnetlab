# Enterprise-Style Campus Network (PNETLab)

A three-tier campus network design and implementation project built using PNETLab. The project was developed in two stages, starting with the campus network foundation and extending it with routing, centralized services, simulated ISP connectivity, and network security.

![Network topology](diagrams/topology.png)

## Network Architecture

The network follows a three-tier hierarchical architecture:

- **Core Layer:** 2 Core Switches (CSW1, CSW2)
- **Distribution Layer:** 4 Layer 3 Distribution Switches (DSW1–DSW4)
- **Access Layer:** 8 Access Switches (ASW1–ASW8)
- **Edge Connectivity:** EDGE Router and ISP Router
- **End Devices:** 16 VPCS and 2 Windows clients
- **Servers:** Windows Server 2016 and Ubuntu Server running Docker

## Task 1: Campus Network Foundation

The first stage focused on building the campus LAN infrastructure.

### Implemented Configurations

- Created VLANs 10–80 to separate network departments.
- Used VTP to distribute VLAN information.
- Configured trunk and access ports across the switching infrastructure.
- Configured Layer 3 SVIs for inter-VLAN routing.
- Implemented HSRP for default gateway redundancy.
- Distributed active gateway responsibilities across the Distribution Layer:
  - DSW1: Active for VLANs 10–40.
  - DSW4: Active for VLANs 50–80.
  - DSW2 and DSW3: Standby gateways for their respective VLAN groups.

### Addressing Scheme

Each user VLAN uses a `/24` subnet.

| VLAN | Network | Default Gateway |
|---|---|---|
| 10–80 | `192.168.X.0/24` | `192.168.X.1` |

[Task 1 Documentation (PDF)](task1/Task_1_Documentation.pdf)

## Task 2: Services, Routing and Security

The second stage extended the campus network by introducing server services, external connectivity, dynamic routing, and access control.

### Routing and ISP Connectivity

- Created VLAN 100 as a transit network connecting the Distribution Layer to the EDGE Router.
- Configured RIPv2 across the Distribution Switches and EDGE Router.
- Configured a default route from the EDGE Router toward the ISP.
- Configured a return static route on the ISP Router for internal campus networks.
- Simulated Internet connectivity using an ISP loopback address: `198.51.100.1`.

### Centralized DHCP

- Installed and configured the DHCP Server role on Windows Server 2016.
- Created DHCP scopes for the user VLANs.
- Configured DHCP relay using `ip helper-address` on the Distribution Switch SVIs.
- Used the server network (VLAN 90) to host centralized network services.

### Docker Web Server

- Configured an Ubuntu Server as the Docker host.
- Installed Docker and deployed an Nginx container.
- Exposed the Nginx service through TCP port 80.
- Assigned the Docker host the address `192.168.90.20`.
- Tested web access from a Windows client.

### Access Control Lists (ACLs)

Configured extended ACLs on the EDGE Router to control traffic between user VLANs, the Docker Web Server, and the simulated Internet.

Two separate ACLs were used:

- `DOCKER-HTTP-OUT`: Controls HTTP access to the Docker Web Server.
- `INTERNET-OUT`: Controls access to the simulated Internet destination.

### ACL Verification Results

| Test | Result |
|---|---|
| VLAN 10 to the web server (HTTP) | Blocked |
| VLAN 20 to the web server (HTTP) | Allowed |
| VLAN 20 to the simulated Internet | Blocked |

[Task 2 Documentation (PDF)](task2/Task2_Documentation.pdf)

## Implementation Challenges & Troubleshooting

One of the main learning outcomes of this project was troubleshooting interactions between different network services and configurations.

### 1. DHCP Relay and ACL Interaction

During the initial security configuration, ACLs were applied on Distribution Layer SVIs. This interfered with DHCP address assignment.

After troubleshooting, the ACLs were moved to the EDGE Router, where traffic could be controlled according to its outgoing interface.

This allowed DHCP relay traffic and other permitted traffic to pass while applying the intended HTTP and Internet access restrictions.

### 2. Separating Security Policies by Traffic Destination

The project required different access policies for the internal Docker Web Server and the simulated Internet.

Instead of using one ACL for all traffic, two separate ACLs were configured on different EDGE Router interfaces:

- Traffic toward the Docker Server exits through `Ethernet0/2`.
- Traffic toward the ISP exits through `Ethernet0/1`.

This made it possible to apply different restrictions depending on the destination.

### 3. Integrating Multiple Network Services

The second stage required several services to work together:

- DHCP Server in VLAN 90.
- DHCP relay on the Distribution Layer.
- RIPv2 between the Distribution Layer and EDGE Router.
- Docker-based Nginx service.
- ISP routing and extended ACLs.

Troubleshooting involved checking connectivity, routing paths, service configuration, and ACL behavior across these components.

## Repository Structure

| Folder | Contents |
|---|---|
| `task1/` | Task 1 documentation |
| `task2/` | Task 2 documentation |
| `diagrams/` | Original Excalidraw source and exported topology image |
| `lab/` | PNETLab lab export |

## Running the Lab

Import `lab/pnetlab_export-20261218-041246.zip` into PNETLab.

The following device images must be supplied separately:

- `i86bi_Linux-L2-AdvEnterpriseK9-M_152_May_2018.bin` (switches)
- `i86bi_Linux-L3-AdvEnterpriseK9-M2_157_3_May_2018.bin` (routers)
- `winserver-S2016-R2-x64`
- `linux-ubuntu-server-20.04`

**Important:** The included lab export contains the topology, VPCS settings, and switch configurations saved before Task 2 implementation. It does not represent the complete final configuration.

Task 2 configurations must be applied using the documentation. VLAN creation, DHCP scopes, and the Docker container also require manual setup.

## Technologies & Concepts

- PNETLab
- Cisco IOS Switching and Routing
- VLANs and VTP
- Trunking and Inter-VLAN Routing
- HSRP
- RIPv2
- DHCP and DHCP Relay
- Docker and Nginx
- Extended ACLs
- Static and Default Routing

## Author

**Tasniem Ahmed**
