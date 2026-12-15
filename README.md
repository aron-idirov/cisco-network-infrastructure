# Network Infrastructure Design

Enterprise network infrastructure and structured cabling system (SCS)
design using Cisco Packet Tracer and Diagrams.net.

## Overview

This academic engineering project focuses on the design, configuration,
and simulation of a local area network (LAN) for a manufacturing enterprise.

The proposed infrastructure covers:

- 3 separate buildings
- 10 organizational departments
- 200 workstations
- 50 peripheral devices
- 10 VLAN segments
- Hybrid network topology combining ring and tree architectures

The project covers both physical infrastructure planning and logical
network configuration, from floor plan development and equipment
selection to network simulation and connectivity testing.

## Structured Cabling System Design

The physical infrastructure design includes:

- Floor plan development in Diagrams.net
- Horizontal and vertical cable route planning
- Placement of 23 telecommunications outlets on the ground floor
- Cat.6 UTP cable selection
- Cable duct and conduit selection
- 42U telecommunications rack selection
- Patch panel and cable management planning
- Network equipment selection
- Uninterruptible power supply (UPS) selection
- Equipment and materials specification
- Review of applicable GOST standards

![Floor Plan](screenshots/floor-plan.PNG)

## Network Topology

The network uses a hybrid architecture:

- Ring topology between buildings
- Tree topology within individual buildings
- Layer 3 switches as building-level network nodes
- Layer 2 switches for end-device connectivity
- Gigabit Ethernet connections between switches
- Fast Ethernet connections to end devices
- Dedicated VLAN for each organizational department

The Packet Tracer simulation uses representative end devices
rather than all 250 planned endpoints.

![Network Topology](screenshots/network-topology.PNG)

## Implemented Technologies

- IPv4 addressing
- TCP/IP networking
- CIDR and VLSM subnetting
- VLAN segmentation
- IEEE 802.1Q VLAN tagging
- Layer 2 and Layer 3 switching
- Access and trunk port configuration
- Inter-VLAN routing
- Router subinterface configuration
- Fast Ethernet and Gigabit Ethernet
- ICMP connectivity testing
- Packet transmission simulation

## Network Equipment

| Equipment | Model |
|---|---|
| Layer 2 Switch | Cisco Catalyst 2960 |
| Layer 3 Switch | Cisco Catalyst 3650 |
| Router | Cisco 1941 |
| Twisted Pair Cable | Cat.6 UTP |
| Telecommunications Rack | 42U |
| Patch Panel | Hyperline Cat.6, 24-port |
| UPS | APC Smart-UPS |
| Telecommunications Outlet | Legrand Valena RJ-45 |

## Network Configuration

The network configuration includes:

- Subdivision of the assigned IPv4 address block using VLSM
- IP address and subnet mask assignment
- Default gateway configuration
- VLAN creation and port assignment
- Access and trunk port configuration
- Layer 3 switch configuration
- Router subinterface configuration
- Routing table analysis

## Testing and Validation

Network connectivity was tested in Cisco Packet Tracer using:

- ICMP ping requests within the same VLAN
- ICMP ping requests between different VLANs
- Inter-building communication
- Router accessibility testing
- Packet transmission analysis in Simulation Mode

The tests documented in the project report demonstrate successful
communication within and between the tested network segments.

## Key Competencies

- Network infrastructure design
- Structured cabling system (SCS) planning
- Physical and logical network architecture
- Cable route and equipment placement planning
- Equipment and materials selection
- IP addressing and subnetting
- Routing and switching
- Network device configuration
- Network diagnostics and troubleshooting
- Technical and regulatory documentation

## Tools

- Cisco Packet Tracer
- Cisco IOS
- Diagrams.net (draw.io)

## Repository Structure

    network-infrastructure-design/
    ├── README.md
    ├── network-infrastructure.pkt
    ├── screenshots/
    │   ├── floor-plan.png
    │   └── network-topology.png
    └── docs/
        └── project-report-ru.pdf

## How to Run

1. Install Cisco Packet Tracer.
2. Download `network-infrastructure.pkt` from this repository.
3. Open the project in Cisco Packet Tracer.
4. Explore the network topology and device configurations.
5. Test connectivity between network segments.
6. Use Simulation Mode to analyze packet transmission.

## Documentation

The full project report includes physical infrastructure design,
equipment selection, network topology development, IP addressing,
device configuration, and connectivity testing.

The original report is available in Russian.

[View Project Report (PDF, Russian)](docs/project-report-ru.pdf)

## Author & Academic Supervisor

**Author:** Aron Idirоv

**Academic Supervisor:** Elena Belova

**University:** ETU "LETI"

**Course:** Computer Networks

**Year:** 2025
