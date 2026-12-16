# Cisco Enterprise Network Design & Implementation

A Cisco Packet Tracer project demonstrating a multi-routing-domain enterprise network with VLSM-based addressing, dynamic routing, route redistribution, centralized DHCP, NAT, access-control policies, and internal email services.

> **Documentation status:** This repository documents the requirements supplied with the project brief and the individual host-allocation schedule. Device-level details, subnet assignments, and test outcomes should be completed from the final Packet Tracer simulation before being presented as verified results.

## Project overview

The network is designed and simulated in **Cisco Packet Tracer**. The assignment requires multiple routing domains to communicate through routers that perform route redistribution, while selected services and security policies are implemented across the topology.

### Assignment requirements

- Apply **VLSM** to the networks identified as A through K.
- Configure the routing protocol specified for each topology block: **EIGRP, OSPF (Areas 1 and 2), and RIP**.
- Configure **route redistribution** on routers connecting different routing domains.
- Provide DHCP addressing to hosts in the EIGRP, OSPF Areas 1 and 2, and RIP domains using the DHCP server in the bottom block of the topology.
- Configure **NAT on Router6** for Network A using the NAT address specified by the assignment.
- Restrict one designated PC in Network A from accessing the web server.
- Restrict all hosts in Network D from accessing the web server.
- Configure the mail server in the first block so hosts in that block can exchange email.

## Host allocation

The following host requirements are taken from the individual assignment schedule.

| Network | Required hosts |
|---|---:|
| A | 11,982 |
| B | 6,995 |
| C | 71,655 |
| D | 41,668 |
| E | 50,438 |
| F | 20,006 |
| G | 94,351 |
| H | 111,081 |
| I | 83,370 |
| J | 70,895 |
| K | 5,362 |

> The final subnet address, prefix length, usable range, broadcast address, and gateway for each network should be added to the report after validating the VLSM plan against the address allocation and topology.

## Repository structure

```text
.
├── README.md
├── docs/
│   └── PROJECT_REPORT.md
├── packet-tracer/
│   └── Mustan_221764.pkt
├── screenshots/
│   ├── OSPF-AREA1-topology.png
│   ├── RIP-topology-topology.png
│   ├── OSPF-AREA2-topology.png
│   ├── EIGRP5-Topology.png
│   ├── Ips_And_Host_details.png
│   └── connectivity-tests.png
└── demo/
    └── ProjectDemo.mp4
```

## Technology and concepts

- Cisco Packet Tracer
- IPv4 addressing and VLSM
- EIGRP, OSPF, and RIP
- Route redistribution
- DHCP
- Network Address Translation (NAT)
- Access Control Lists (ACLs)
- DNS/HTTP web-service testing, where configured
- Email server and client configuration

## Demonstration

A demonstration video is planned to show the topology and packet flow between selected end devices using Packet Tracer Simulation Mode.

**Video:** Add the published video URL in [`demo/demo-video-link.md`](demo/demo-video-link.md).

## Verification evidence

Add genuine screenshots from the completed simulation to the `screenshots/` directory. Recommended evidence includes:

1. Full network topology.
2. IP configuration and VLSM/subnet allocation.
3. Routing tables and routing-protocol status.
4. DHCP lease/address assignment.
5. NAT translation verification.
6. Successful permitted traffic and blocked web-server traffic.
7. Successful email exchange between hosts in the first block.
8. Simulation Mode packet path between two PCs.

Do not mark a test as passed unless it has been run and captured in Packet Tracer.

## How to open the project

1. Install a compatible version of Cisco Packet Tracer.
2. Clone or download this repository.
3. Open `packet-tracer/Mustan_221764.pkt` in Packet Tracer.
4. Inspect the topology and device configurations.
5. Use **Simulation Mode** to observe packet movement and inspect the PDU details.

## Documentation

See [`docs/PROJECT_REPORT.md`](docs/PROJECT_REPORT.md) for the technical report, including the design requirements, addressing plan, routing design, services, security policies, and validation checklist.

## Notes

This is an academic network simulation. Before publishing the repository publicly, remove or mask personal identifiers and any real public IP addresses, credentials, passwords, or other sensitive configuration data. Use sanitized screenshots and configuration excerpts.
# Cisco-Enterprise-Network-Design
