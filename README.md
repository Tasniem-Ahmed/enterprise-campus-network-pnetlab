# Enterprise-Style Campus Network (PNETLab)

Design and implementation of a three-tier campus network (Core, Distribution, Access), built in two tasks as one project.

![Network topology](diagrams/topology.png)

## Topology

- 2 core, 4 distribution and 8 access switches
- EDGE router and ISP router
- 16 VPCS and 2 Windows clients
- Windows Server 2016 (DHCP) and Ubuntu Server (Docker)

## Task 1: Campus network foundation

- VLANs 10-80 (`192.168.X.0/24`, gateway `192.168.X.1`) distributed with VTP
- Trunk and access ports
- SVIs and HSRP gateway redundancy
- Connectivity and HSRP failover tests

[Documentation (PDF)](task1/Task_1_Documentation.pdf) · [Earlier Word version](task1/Task_1_Documentation.docx)

## Task 2: Services, routing and security

- RIPv2 with a default route, over a VLAN 100 transit network
- ISP connectivity; the Internet is **simulated** by a loopback (`198.51.100.1`)
- Centralized DHCP on Windows Server 2016 with DHCP relay
- Nginx web server in Docker (`192.168.90.20`)
- Extended ACLs on the EDGE router

ACL results shown in the documentation:

| Test | Result |
|---|---|
| VLAN 10 to the web server (HTTP) | Blocked |
| VLAN 20 to the web server (HTTP) | Allowed |
| VLAN 20 to the simulated Internet | Blocked |

[Documentation (PDF)](task2/Task2_Documentation.pdf)

## Repository contents

| Folder | Contents |
|---|---|
| `task1/` | Task 1 documentation |
| `task2/` | Task 2 documentation |
| `diagrams/` | Excalidraw source (open with Excalidraw or the Obsidian plugin) and topology image |
| `lab/` | PNETLab export |

## Running the lab

Import `lab/pnetlab_export-20261218-041246.zip` into PNETLab. You need to supply these images yourself:

- `i86bi_Linux-L2-AdvEnterpriseK9-M_152_May_2018.bin` (switches)
- `i86bi_Linux-L3-AdvEnterpriseK9-M2_157_3_May_2018.bin` (routers)
- `winserver-S2016-R2-x64`
- `linux-ubuntu-server-20.04`

**Note:** the export holds the topology, VPCS settings and switch configurations saved before Task 2. Apply the Task 2 configuration from its documentation. VLAN creation, DHCP scopes and the Docker container also need to be set up manually.

## Author

Tasniem Ahmed
