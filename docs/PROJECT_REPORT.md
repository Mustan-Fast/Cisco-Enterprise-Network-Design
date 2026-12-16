# Computer Networks Project – Spring 2024

| Field | Value |
|---|---|
| Sr. | 43 |
| Roll No. | 22I-1764 |
| Student | Mustan Sir Hussain |
| Assigned public IP | 121.48.93.127 |
| Assigned private IP (for NAT) | 192.12.45.67 |
| Tool | Cisco Packet Tracer (Instructor version) |
| Packet Tracer file | `Mustan_221764.pkt` |

---

## 1. Requirement checklist

| # | Requirement | How it is solved | Section |
|---|---|---|---|
| 1 | Use the assigned IPs as network addresses | All public networks are carved from `121.48.0.0` (the /15 that contains 121.48.93.127); Network A uses the private block `192.12.0.0/18` | 3 |
| 2 | Host counts per network (A–K) | Each network sized from the host table | 3 |
| 3 | Routing method per block | OSPF Area 1, RIP v2, OSPF Area 2, EIGRP 5 | 5 |
| 4 | Redistribution between blocks | Router-4, Router13, Router17 | 5.5 |
| 5 | DHCP for EIGRP, OSPF 1, OSPF 2 and RIP hosts | Central DHCP server in Network K + `ip helper-address` | 6 |
| 6 | VLSM, /30 between routers | 11 LAN blocks of different sizes, 23 point-to-point /30 links | 3 |
| 7 | NAT on Router-0 with Network A | PAT + static NAT using the private IP 192.12.45.67 | 7 |
| 8 | Block one PC of A, and all of D, from the web server | Extended ACLs on Router-0 and Router11 | 8 |
| 9 | Mail server in first block, e-mail on all hosts | Mail server in Network C, accounts for all 6 hosts of A, B, C | 9 |

---

## 2. Topology overview

```
 OSPF Area 1            RIP v2                 OSPF Area 2             EIGRP 5
 (Nets A, B, C)         (Nets D, E, F)         (Nets G, H, I)          (Nets J, K)
 Router-0..Router-3     Router8..Router12      Router14..Router16      R1..R4
        \                    |                      |                     |
         Router-4 ---------- + ---------- Router13 --+---- Router15 ... Router17 ---- R4
        (OSPF 1 <-> RIP)               (RIP <-> OSPF 2)           (OSPF 2 <-> EIGRP 5)
```

| Block | Protocol | Routers | LANs |
|---|---|---|---|
| 1 | OSPF Area 1 (process 1) | Router-0, Router-1, Router-2, Router-3, Router-4 | A, B, C (+ Mail server) |
| 2 | RIP version 2 | Router-4, Router8, Router9, Router10, Router11, Router12, Router13 | D, E, F |
| 3 | OSPF Area 2 (process 2) | Router13, Router14, Router15, Router16, Router17 | G, H (Web server), I |
| 4 | EIGRP AS 5 | Router17, R1, R2, R3, R4 | J, K (DHCP server) |

Redistribution routers (they belong to two blocks):

| Router | Joins | Redistribution |
|---|---|---|
| Router-4 | OSPF 1 ⇄ RIP | RIP into OSPF 1, OSPF 1 into RIP |
| Router13 | RIP ⇄ OSPF 2 | RIP into OSPF 2, OSPF 2 into RIP |
| Router17 | OSPF 2 ⇄ EIGRP 5 | EIGRP into OSPF 2, OSPF 2 into EIGRP |

Each pair of blocks has exactly one redistribution router, so no routing loops can form. Area 1 and Area 2 are two separate OSPF domains with no Area 0, so they are separate OSPF processes (1 and 2) that exchange routes through RIP.

---

## 3. IP addressing plan (VLSM)

### 3.1 Base network

The assigned public address 121.48.93.127 lies in `121.48.0.0/15`, so the plan starts at **121.48.0.0**. Networks are allocated **largest first**, each aligned to its own block size, so there are no overlaps. Network A uses the assigned private block `192.12.0.0/18`, which contains the NAT address 192.12.45.67.

Prefix choice: the smallest block whose usable hosts (2ⁿ − 2) cover the requirement.

### 3.2 LAN networks

| Net | Hosts needed | Prefix | Mask | Network | Gateway (router) | Usable range | Broadcast | Usable hosts |
|---|---|---|---|---|---|---|---|---|
| H | 111,081 | /15 | 255.254.0.0 | 121.48.0.0 | 121.48.0.1 (Router16 Fa0/1) | 121.48.0.1 – 121.49.255.254 | 121.49.255.255 | 131,070 |
| G | 94,351 | /15 | 255.254.0.0 | 121.50.0.0 | 121.50.0.1 (Router14) | 121.50.0.1 – 121.51.255.254 | 121.51.255.255 | 131,070 |
| I | 83,370 | /15 | 255.254.0.0 | 121.52.0.0 | 121.52.0.1 (Router16 Fa0/0) | 121.52.0.1 – 121.53.255.254 | 121.53.255.255 | 131,070 |
| C | 71,655 | /15 | 255.254.0.0 | 121.54.0.0 | 121.54.0.1 (Router-1 Fa0/1) | 121.54.0.1 – 121.55.255.254 | 121.55.255.255 | 131,070 |
| J | 70,895 | /15 | 255.254.0.0 | 121.56.0.0 | 121.56.0.1 (R3) | 121.56.0.1 – 121.57.255.254 | 121.57.255.255 | 131,070 |
| E | 50,438 | /16 | 255.255.0.0 | 121.58.0.0 | 121.58.0.1 (Router10) | 121.58.0.1 – 121.58.255.254 | 121.58.255.255 | 65,534 |
| D | 41,668 | /16 | 255.255.0.0 | 121.59.0.0 | 121.59.0.1 (Router11) | 121.59.0.1 – 121.59.255.254 | 121.59.255.255 | 65,534 |
| F | 20,006 | /17 | 255.255.128.0 | 121.60.0.0 | 121.60.0.1 (Router12) | 121.60.0.1 – 121.60.127.254 | 121.60.127.255 | 32,766 |
| A | 11,982 | /18 | 255.255.192.0 | 192.12.0.0 (private) | 192.12.0.1 (Router-0) | 192.12.0.1 – 192.12.63.254 | 192.12.63.255 | 16,382 |
| B | 6,995 | /19 | 255.255.224.0 | 121.60.128.0 | 121.60.128.1 (Router-1 Fa0/0) | 121.60.128.1 – 121.60.159.254 | 121.60.159.255 | 8,190 |
| K | 5,362 | /19 | 255.255.224.0 | 121.60.160.0 | 121.60.160.1 (R1) | 121.60.160.1 – 121.60.191.254 | 121.60.191.255 | 8,190 |

Total requirement is 567,803 hosts; every block covers its requirement.

### 3.3 Point-to-point links (/30, 4 addresses each)

The 23 router links use consecutive /30 subnets of `121.60.192.0`, mask `255.255.255.252`. Link R-n has network address `121.60.192.(4×(n−1))`. The spare `121.60.192.92/30` is used for the NAT loopback (section 7).

A ⚠ next to an interface means that router's interface table was not in the screenshots, so the port is inferred from the cabling pattern. Check it with `show ip interface brief`.

| Link | Network | End 1 | End 2 | Block |
|---|---|---|---|---|
| R-1 | 121.60.192.0/30 | R1 Se0/1/0 .1 | R2 Se0/0/0 .2 ⚠ | EIGRP |
| R-2 | 121.60.192.4/30 | R1 Se0/2/0 .5 | R3 Se0/0/0 .6 ⚠ | EIGRP |
| R-3 | 121.60.192.8/30 | R2 Se0/1/0 .9 ⚠ | R3 Se0/1/0 .10 ⚠ | EIGRP |
| R-4 | 121.60.192.12/30 | R2 Se0/2/0 .13 ⚠ | R4 Se0/2/0 .14 | EIGRP |
| R-5 | 121.60.192.16/30 | R3 Se0/2/0 .17 ⚠ | R4 Se0/1/0 .18 | EIGRP |
| R-6 | 121.60.192.20/30 | R4 Se0/0/0 .21 | Router17 Se0/0/0 .22 | EIGRP |
| R-7 | 121.60.192.24/30 | Router17 Se0/3/0 .25 | Router15 Se0/3/0 .26 | OSPF 2 |
| R-8 | 121.60.192.28/30 | Router15 Se0/1/0 .29 | Router16 Se0/1/0 .30 | OSPF 2 |
| R-9 | 121.60.192.32/30 | Router15 Se0/0/0 .33 | Router14 Se0/0/0 .34 ⚠ | OSPF 2 |
| R-10 | 121.60.192.36/30 | Router15 Se0/2/0 .37 | Router13 Se0/2/0 .38 | OSPF 2 |
| R-11 | 121.60.192.40/30 | Router13 Se0/1/0 .41 | Router12 Se0/0/0 .42 ⚠ | RIP |
| R-12 | 121.60.192.44/30 | Router13 Se0/0/0 .45 | Router10 Se0/0/0 .46 | RIP |
| R-13 | 121.60.192.48/30 | Router10 Se0/3/0 .49 | Router12 Se0/1/0 .50 ⚠ | RIP |
| R-14 | 121.60.192.52/30 | Router11 Se0/1/0 .53 ⚠ | Router12 Se0/2/0 .54 ⚠ | RIP |
| R-15 | 121.60.192.56/30 | Router10 Se0/2/0 .57 | Router9 Se0/1/0 .58 ⚠ | RIP |
| R-16 | 121.60.192.60/30 | Router9 Se0/2/0 .61 ⚠ | Router11 Se0/0/0 .62 ⚠ | RIP |
| R-17 | 121.60.192.64/30 | Router8 Se0/1/0 .65 ⚠ | Router9 Se0/0/0 .66 ⚠ | RIP |
| R-18 | 121.60.192.68/30 | Router8 Se0/0/0 .69 ⚠ | Router-4 Se0/1/0 .70 | RIP |
| R-19 | 121.60.192.72/30 | Router-4 Se0/0/0 .73 | Router-3 Se0/2/0 .74 ⚠ | OSPF 1 |
| R-20 | 121.60.192.76/30 | Router-3 Se0/0/0 .77 ⚠ | Router-1 Se0/2/0 .78 | OSPF 1 |
| R-21 | 121.60.192.80/30 | Router-3 Se0/1/0 .81 ⚠ | Router-2 Se0/0/0 .82 ⚠ | OSPF 1 |
| R-22 | 121.60.192.84/30 | Router-2 Se0/1/0 .85 ⚠ | Router-1 Se0/1/0 .86 ⚠ | OSPF 1 |
| R-23 | 121.60.192.88/30 | Router-1 Se0/0/0 .89 | Router-0 Se0/0/0 .90 | OSPF 1 |

Note on R-22: in the screenshot, Router-1's Se0/1/0 and Se0/3/0 are both down with no IP, so the R-22 link is not configured yet. The routing commands below use `network` statements that cover the whole /30, so they work whichever end gets .85 or .86.

### 3.4 Static hosts

| Device | Network | IP | Mask | Gateway |
|---|---|---|---|---|
| Mail Server | C | 121.54.0.2 | 255.254.0.0 | 121.54.0.1 |
| Web Server | H | 121.48.0.2 | 255.254.0.0 | 121.48.0.1 |
| DHCP Server | K | 121.60.160.2 | 255.255.224.0 | 121.60.160.1 |

All PCs and laptops use DHCP.

---

## 4. How to apply the configurations

1. Click the router → **CLI** tab → press Enter → type `enable`, then `configure terminal`.
2. Paste the block for that router.
3. Save with `end` then `copy running-config startup-config`.

Common to every serial interface: `no shutdown` and `clock rate 64000`. The clock rate is only accepted on the DCE end of a cable; on the DTE end Packet Tracer prints "applies only to DCE interface", which is harmless.

If your Packet Tracer file already has some of these addresses configured, keep them. The routing commands only depend on the /30 networks, not on which end has which host address.

---

## 5. Routing configuration

### 5.1 OSPF Area 1 (process 1): Router-0, Router-1, Router-2, Router-3

**Router-0** – gateway of Network A, runs NAT and the Laptop3 ACL (details in sections 7 and 8)

```
hostname Router-0
no ip domain-lookup
!
access-list 1 permit 192.12.0.0 0.0.63.255
access-list 101 deny ip host 192.12.45.68 host 121.48.0.2
access-list 101 permit ip any any
!
interface FastEthernet0/0
 description Network A
 ip address 192.12.0.1 255.255.192.0
 ip helper-address 121.60.160.2
 ip nat inside
 ip access-group 101 in
 no shutdown
interface Serial0/0/0
 description R-23 to Router-1
 ip address 121.60.192.90 255.255.255.252
 clock rate 64000
 ip nat outside
 no shutdown
interface Loopback0
 description Public address pool for static NAT
 ip address 121.60.192.94 255.255.255.252
 ip ospf network point-to-point
!
ip nat inside source static 192.12.45.67 121.60.192.93
ip nat inside source list 1 interface Serial0/0/0 overload
!
router ospf 1
 passive-interface FastEthernet0/0
 network 192.12.0.0 0.0.63.255 area 1
 network 121.60.192.88 0.0.0.3 area 1
 network 121.60.192.92 0.0.0.3 area 1
```

**Router-1** – gateway of Networks B and C

```
hostname Router-1
no ip domain-lookup
!
interface FastEthernet0/0
 description Network B
 ip address 121.60.128.1 255.255.224.0
 ip helper-address 121.60.160.2
 no shutdown
interface FastEthernet0/1
 description Network C
 ip address 121.54.0.1 255.254.0.0
 ip helper-address 121.60.160.2
 no shutdown
interface Serial0/0/0
 description R-23 to Router-0
 ip address 121.60.192.89 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-22 to Router-2
 ip address 121.60.192.86 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-20 to Router-3
 ip address 121.60.192.78 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 1
 passive-interface FastEthernet0/0
 passive-interface FastEthernet0/1
 network 121.60.128.0 0.0.31.255 area 1
 network 121.54.0.0 0.1.255.255 area 1
 network 121.60.192.88 0.0.0.3 area 1
 network 121.60.192.84 0.0.0.3 area 1
 network 121.60.192.76 0.0.0.3 area 1
```

**Router-2** – transit router

```
hostname Router-2
no ip domain-lookup
!
interface Serial0/0/0
 description R-21 to Router-3
 ip address 121.60.192.82 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-22 to Router-1
 ip address 121.60.192.85 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 1
 network 121.60.192.80 0.0.0.3 area 1
 network 121.60.192.84 0.0.0.3 area 1
```

**Router-3** – transit router

```
hostname Router-3
no ip domain-lookup
!
interface Serial0/0/0
 description R-20 to Router-1
 ip address 121.60.192.77 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-21 to Router-2
 ip address 121.60.192.81 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-19 to Router-4
 ip address 121.60.192.74 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 1
 network 121.60.192.76 0.0.0.3 area 1
 network 121.60.192.80 0.0.0.3 area 1
 network 121.60.192.72 0.0.0.3 area 1
```

Router-4 (the Area 1 / RIP boundary) is in section 5.5.

### 5.2 RIP version 2: Router8 to Router12

RIP v2 with `no auto-summary` is required because the networks are VLSM and subnets of one classful network.

**Router8**

```
hostname Router8
no ip domain-lookup
!
interface Serial0/0/0
 description R-18 to Router-4
 ip address 121.60.192.69 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-17 to Router9
 ip address 121.60.192.65 255.255.255.252
 clock rate 64000
 no shutdown
!
router rip
 version 2
 no auto-summary
 network 121.0.0.0
```

**Router9**

```
hostname Router9
no ip domain-lookup
!
interface Serial0/0/0
 description R-17 to Router8
 ip address 121.60.192.66 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-15 to Router10
 ip address 121.60.192.58 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-16 to Router11
 ip address 121.60.192.61 255.255.255.252
 clock rate 64000
 no shutdown
!
router rip
 version 2
 no auto-summary
 network 121.0.0.0
```

**Router10** – gateway of Network E

```
hostname Router10
no ip domain-lookup
!
interface FastEthernet0/0
 description Network E
 ip address 121.58.0.1 255.255.0.0
 ip helper-address 121.60.160.2
 no shutdown
interface Serial0/0/0
 description R-12 to Router13
 ip address 121.60.192.46 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-15 to Router9
 ip address 121.60.192.57 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/3/0
 description R-13 to Router12
 ip address 121.60.192.49 255.255.255.252
 clock rate 64000
 no shutdown
!
router rip
 version 2
 no auto-summary
 passive-interface FastEthernet0/0
 network 121.0.0.0
```

**Router11** – gateway of Network D, blocks Network D from the Web Server (section 8)

```
hostname Router11
no ip domain-lookup
!
access-list 110 deny ip 121.59.0.0 0.0.255.255 host 121.48.0.2
access-list 110 permit ip any any
!
interface FastEthernet0/0
 description Network D
 ip address 121.59.0.1 255.255.0.0
 ip helper-address 121.60.160.2
 ip access-group 110 in
 no shutdown
interface Serial0/0/0
 description R-16 to Router9
 ip address 121.60.192.62 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-14 to Router12
 ip address 121.60.192.53 255.255.255.252
 clock rate 64000
 no shutdown
!
router rip
 version 2
 no auto-summary
 passive-interface FastEthernet0/0
 network 121.0.0.0
```

**Router12** – gateway of Network F

```
hostname Router12
no ip domain-lookup
!
interface FastEthernet0/0
 description Network F
 ip address 121.60.0.1 255.255.128.0
 ip helper-address 121.60.160.2
 no shutdown
interface Serial0/0/0
 description R-11 to Router13
 ip address 121.60.192.42 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-13 to Router10
 ip address 121.60.192.50 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-14 to Router11
 ip address 121.60.192.54 255.255.255.252
 clock rate 64000
 no shutdown
!
router rip
 version 2
 no auto-summary
 passive-interface FastEthernet0/0
 network 121.0.0.0
```

Router-4 and Router13 (the RIP boundary routers) are in section 5.5.

### 5.3 OSPF Area 2 (process 2): Router14, Router15, Router16

**Router14** – gateway of Network G

```
hostname Router14
no ip domain-lookup
!
interface FastEthernet0/0
 description Network G
 ip address 121.50.0.1 255.254.0.0
 ip helper-address 121.60.160.2
 no shutdown
interface Serial0/0/0
 description R-9 to Router15
 ip address 121.60.192.34 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 2
 passive-interface FastEthernet0/0
 network 121.50.0.0 0.1.255.255 area 2
 network 121.60.192.32 0.0.0.3 area 2
```

**Router15** – transit router (four serial links)

```
hostname Router15
no ip domain-lookup
!
interface Serial0/0/0
 description R-9 to Router14
 ip address 121.60.192.33 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-8 to Router16
 ip address 121.60.192.29 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-10 to Router13
 ip address 121.60.192.37 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/3/0
 description R-7 to Router17
 ip address 121.60.192.26 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 2
 network 121.60.192.32 0.0.0.3 area 2
 network 121.60.192.28 0.0.0.3 area 2
 network 121.60.192.36 0.0.0.3 area 2
 network 121.60.192.24 0.0.0.3 area 2
```

**Router16** – gateway of Networks H (Web Server) and I

```
hostname Router16
no ip domain-lookup
!
interface FastEthernet0/0
 description Network I
 ip address 121.52.0.1 255.254.0.0
 ip helper-address 121.60.160.2
 no shutdown
interface FastEthernet0/1
 description Network H (Web Server)
 ip address 121.48.0.1 255.254.0.0
 no shutdown
interface Serial0/1/0
 description R-8 to Router15
 ip address 121.60.192.30 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 2
 passive-interface FastEthernet0/0
 passive-interface FastEthernet0/1
 network 121.52.0.0 0.1.255.255 area 2
 network 121.48.0.0 0.1.255.255 area 2
 network 121.60.192.28 0.0.0.3 area 2
```

Router13 and Router17 (Area 2 boundary routers) are in section 5.5.

### 5.4 EIGRP AS 5: R1, R2, R3, R4

**R1** – gateway of Network K (DHCP server)

```
hostname R1
no ip domain-lookup
!
interface FastEthernet0/0
 description Network K (DHCP Server)
 ip address 121.60.160.1 255.255.224.0
 no shutdown
interface Serial0/1/0
 description R-1 to R2
 ip address 121.60.192.1 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-2 to R3
 ip address 121.60.192.5 255.255.255.252
 clock rate 64000
 no shutdown
!
router eigrp 5
 no auto-summary
 passive-interface FastEthernet0/0
 network 121.60.160.0 0.0.31.255
 network 121.60.192.0 0.0.0.3
 network 121.60.192.4 0.0.0.3
```

**R2** – transit router

```
hostname R2
no ip domain-lookup
!
interface Serial0/0/0
 description R-1 to R1
 ip address 121.60.192.2 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-3 to R3
 ip address 121.60.192.9 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-4 to R4
 ip address 121.60.192.13 255.255.255.252
 clock rate 64000
 no shutdown
!
router eigrp 5
 no auto-summary
 network 121.60.192.0 0.0.0.3
 network 121.60.192.8 0.0.0.3
 network 121.60.192.12 0.0.0.3
```

**R3** – gateway of Network J

```
hostname R3
no ip domain-lookup
!
interface FastEthernet0/0
 description Network J
 ip address 121.56.0.1 255.254.0.0
 ip helper-address 121.60.160.2
 no shutdown
interface Serial0/0/0
 description R-2 to R1
 ip address 121.60.192.6 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-3 to R2
 ip address 121.60.192.10 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-5 to R4
 ip address 121.60.192.17 255.255.255.252
 clock rate 64000
 no shutdown
!
router eigrp 5
 no auto-summary
 passive-interface FastEthernet0/0
 network 121.56.0.0 0.1.255.255
 network 121.60.192.4 0.0.0.3
 network 121.60.192.8 0.0.0.3
 network 121.60.192.16 0.0.0.3
```

**R4** – connects to Router17

```
hostname R4
no ip domain-lookup
!
interface Serial0/0/0
 description R-6 to Router17
 ip address 121.60.192.21 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-5 to R3
 ip address 121.60.192.18 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-4 to R2
 ip address 121.60.192.14 255.255.255.252
 clock rate 64000
 no shutdown
!
router eigrp 5
 no auto-summary
 network 121.60.192.20 0.0.0.3
 network 121.60.192.16 0.0.0.3
 network 121.60.192.12 0.0.0.3
```

### 5.5 Redistribution routers

Only the OSPF-facing or RIP-facing links are listed in each protocol's `network` statements, and RIP is made passive on the link that belongs to the other protocol, so each link runs exactly one protocol.

**Router-4** – OSPF Area 1 ⇄ RIP

```
hostname Router-4
no ip domain-lookup
!
interface Serial0/0/0
 description R-19 to Router-3 (OSPF side)
 ip address 121.60.192.73 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-18 to Router8 (RIP side)
 ip address 121.60.192.70 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 1
 network 121.60.192.72 0.0.0.3 area 1
 redistribute rip subnets
!
router rip
 version 2
 no auto-summary
 passive-interface Serial0/0/0
 network 121.0.0.0
 redistribute ospf 1 metric 3
```

**Router13** – RIP ⇄ OSPF Area 2

```
hostname Router13
no ip domain-lookup
!
interface Serial0/0/0
 description R-12 to Router10 (RIP side)
 ip address 121.60.192.45 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description R-11 to Router12 (RIP side)
 ip address 121.60.192.41 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/2/0
 description R-10 to Router15 (OSPF side)
 ip address 121.60.192.38 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 2
 network 121.60.192.36 0.0.0.3 area 2
 redistribute rip subnets
!
router rip
 version 2
 no auto-summary
 passive-interface Serial0/2/0
 network 121.0.0.0
 redistribute ospf 2 metric 3
```

**Router17** – OSPF Area 2 ⇄ EIGRP 5

```
hostname Router17
no ip domain-lookup
!
interface Serial0/0/0
 description R-6 to R4 (EIGRP side)
 ip address 121.60.192.22 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/3/0
 description R-7 to Router15 (OSPF side)
 ip address 121.60.192.25 255.255.255.252
 clock rate 64000
 no shutdown
!
router ospf 2
 network 121.60.192.24 0.0.0.3 area 2
 redistribute eigrp 5 subnets
!
router eigrp 5
 no auto-summary
 network 121.60.192.20 0.0.0.3
 redistribute ospf 2 metric 10000 100 255 1 1500
```

---

## 6. DHCP

### 6.1 Server

The DHCP server is `Server-PT DHCP` in Network K, with static address 121.60.160.2 / 255.255.224.0 / gateway 121.60.160.1.

Open the server → **Services → DHCP**, switch the service **On**, and create one pool per network. Rename or edit the default `serverPool` for Network K. DNS server can stay `0.0.0.0`.

| Pool name | Default gateway | Start IP | Subnet mask | Max users |
|---|---|---|---|---|
| NetA | 192.12.0.1 | 192.12.45.67 | 255.255.192.0 | 100 |
| NetB | 121.60.128.1 | 121.60.128.2 | 255.255.224.0 | 100 |
| NetC | 121.54.0.1 | 121.54.0.3 | 255.254.0.0 | 100 |
| NetD | 121.59.0.1 | 121.59.0.2 | 255.255.0.0 | 100 |
| NetE | 121.58.0.1 | 121.58.0.2 | 255.255.0.0 | 100 |
| NetF | 121.60.0.1 | 121.60.0.2 | 255.255.128.0 | 100 |
| NetG | 121.50.0.1 | 121.50.0.2 | 255.254.0.0 | 100 |
| NetI | 121.52.0.1 | 121.52.0.2 | 255.254.0.0 | 100 |
| NetJ | 121.56.0.1 | 121.56.0.2 | 255.254.0.0 | 100 |
| NetK | 121.60.160.1 | 121.60.160.3 | 255.255.224.0 | 100 |

Notes:
- The start IPs skip the gateway, and also skip the static servers (.2 in Network C and Network K).
- Network A's pool starts at **192.12.45.67**, so the first host to request an address gets exactly the assigned private IP, which makes the NAT and ACL demo predictable (section 7 and 8).
- Max users is set to 100 because each network only has 2 to 3 real devices. The pools' subnet masks still reflect the full VLSM sizes.
- Network H has no DHCP pool because it only holds the static Web Server.

### 6.2 Relay agents (`ip helper-address 121.60.160.2`)

Hosts in other networks reach the DHCP server through a relay on their gateway interface.

| Network | Router and interface |
|---|---|
| A | Router-0 Fa0/0 |
| B | Router-1 Fa0/0 |
| C | Router-1 Fa0/1 |
| D | Router11 Fa0/0 |
| E | Router10 Fa0/0 |
| F | Router12 Fa0/0 |
| G | Router14 Fa0/0 |
| I | Router16 Fa0/0 |
| J | R3 Fa0/0 |
| K | none, the DHCP server is on this LAN |

The DHCP replies go back to the relay address (for example 192.12.0.1 for Network A), so every network that has a relay, including Network A, is advertised in the routing protocols. This is why `192.12.0.0/18` is in Router-0's OSPF configuration.

### 6.3 Hosts

On every PC and laptop: **Desktop → IP Configuration → DHCP**. Then check with `ipconfig` in the Command Prompt.

---

## 7. NAT on Router-0 (Network A)

Router-0 Fa0/0 is the **inside** interface (Network A) and Se0/0/0 toward Router-1 is the **outside** interface. Two translations are configured:

| Type | Command | Purpose |
|---|---|---|
| PAT (overload) | `ip nat inside source list 1 interface Serial0/0/0 overload` | All of Network A (`192.12.0.0/18`) share Router-0's outside address 121.60.192.90 when going out |
| Static NAT | `ip nat inside source static 192.12.45.67 121.60.192.93` | The assigned private IP 192.12.45.67 always appears as 121.60.192.93 |

`121.60.192.93` comes from the spare subnet `121.60.192.92/30`, which sits on Router-0's `Loopback0` (121.60.192.94) and is advertised in OSPF, so replies to it are routed back to Router-0.

**Why the assigned public IP 121.48.93.127 is not used as the NAT address.** It falls inside Network H (`121.48.0.0/15`), where the Web Server lives. The server would treat it as a local address and try to answer on its own LAN instead of sending the reply to its gateway, and the other routers would also route it toward Router16 instead of back to Router-0. A NAT address outside every subnet avoids that.

Verification on Router-0:

```
show ip nat translations
show ip nat statistics
```

After browsing the Web Server from Laptop2, `show ip nat translations` shows `192.12.45.67` mapped to `121.60.192.93`.

---

## 8. Access control

### 8.1 One PC of Network A cannot reach the Web Server

Laptop3 is blocked. Because the DHCP pool for Network A starts at 192.12.45.67:

| Order of DHCP request | Host | Address |
|---|---|---|
| 1st | Laptop2 | 192.12.45.67 |
| 2nd | Laptop3 | 192.12.45.68 |

Switch Laptop2 to DHCP first, then Laptop3. If the order is different, run `ipconfig` on Laptop3 and use its real address in the ACL.

ACL on Router-0, applied **inbound on Fa0/0** so it filters the real private address before NAT:

```
access-list 101 deny ip host 192.12.45.68 host 121.48.0.2
access-list 101 permit ip any any
interface FastEthernet0/0
 ip access-group 101 in
```

### 8.2 All of Network D is blocked from the Web Server

ACL on Router11, applied **inbound on Fa0/0** (the gateway of Network D):

```
access-list 110 deny ip 121.59.0.0 0.0.255.255 host 121.48.0.2
access-list 110 permit ip any any
interface FastEthernet0/0
 ip access-group 110 in
```

The final `permit ip any any` matters. Without it the ACL would also block DHCP and every other kind of traffic.

Verification: `show access-lists` on each router; the match counters increase when a blocked host tries the Web Server.

---

## 9. Mail server and e-mail clients

The Mail Server is in the first block, Network C, at 121.54.0.2.

### 9.1 Server

Server → **Services → EMAIL**: SMTP and POP3 **On**, domain name `project.local`. Add these users:

| User | Password | Host | Network |
|---|---|---|---|
| laptop2 | 1234 | Laptop2 | A |
| laptop3 | 1234 | Laptop3 | A |
| laptop0 | 1234 | Laptop0 | B |
| laptop1 | 1234 | Laptop1 | B |
| pc0 | 1234 | PC0 | C |
| pc1 | 1234 | PC1 | C |

### 9.2 Clients

On each of the six hosts: **Desktop → Email**, then fill in:

| Field | Value |
|---|---|
| Your Name | the host name, for example `Laptop2` |
| Email Address | `user@project.local`, for example `laptop2@project.local` |
| Incoming Mail Server | 121.54.0.2 |
| Outgoing Mail Server | 121.54.0.2 |
| User Name | the user from the table, for example `laptop2` |
| Password | 1234 |

Press **Save**, then **Compose** to send and **Receive** to read.

---

## 10. Testing

### 10.1 Expected results

| # | Test | Expected |
|---|---|---|
| 1 | Every host gets an address with `ipconfig` | Correct network, mask and gateway; Laptop2 = 192.12.45.67, Laptop3 = 192.12.45.68 |
| 2 | `show ip route` on Router-0 | `O` routes for Area 1, `O E2` routes for RIP, Area 2 and EIGRP networks |
| 3 | `show ip route` on Router10 | `R` routes plus redistributed Area 1, Area 2 and EIGRP networks |
| 4 | `show ip route` on R1 | `D` routes for EIGRP and `D EX` routes for the other blocks |
| 5 | Ping from a PC in Network J to a PC in Network B | Success (crosses all four blocks) |
| 6 | Browse `http://121.48.0.2` from Laptop2 (A) | Web page loads |
| 7 | Browse `http://121.48.0.2` from Laptop3 (A) | Fails, ACL 101 counter increases |
| 8 | Browse `http://121.48.0.2` from any PC in Network D | Fails, ACL 110 counter increases |
| 9 | Browse the Web Server from B, C, E, F, G, I, J, K | Works |
| 10 | `show ip nat translations` on Router-0 after test 6 | `192.12.45.67` ⇄ `121.60.192.93` |
| 11 | Send an e-mail from Laptop2 to PC1 and reply | Delivered both ways |
| 12 | Send an e-mail between Laptop0, Laptop1, PC0 and Laptop3 | Delivered |

### 10.2 Useful commands

```
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
show ip eigrp neighbors
show ip rip database
show ip nat translations
show access-lists
```

---

## 11. Assumptions and items to verify

1. **Interface names marked ⚠ in section 3.3** were inferred, because those routers' interface tables were not provided: Router-2, Router-3, Router8, Router9, Router11, Router12, Router14, R2 and R3 (plus the unconfigured R-22 end on Router-1). Run `show ip interface brief` on those routers and change the `interface` line if the port differs. The routing statements do not need to change.
2. **Which end of a /30 gets the lower address** was guessed on the ⚠ ends. If your Packet Tracer file already has the opposite assignment, keep yours.
3. **Router14's LAN port** is assumed to be Fa0/0.
4. **Router-0's NAT address** is `121.60.192.93` (spare /30), not the assigned 121.48.93.127, for the reason in section 7.
5. **Laptop3** is the PC blocked from the Web Server; any other PC in Network A can be chosen by changing ACL 101.
6. **Network A is advertised in OSPF** so the DHCP server can reply to the relay address; NAT is still applied to everything that leaves toward the Web Server.
7. **Switches** (2960) need no configuration; all ports stay in VLAN 1.
8. **Router-1's R-22 link** is shown down in the topology (both ends red); make sure the cable is connected to the interface used in the configuration and that the Router-2 end is up.
9. Save every router with `copy running-config startup-config` and save the `.pkt` file before submission.
