# Hotel Network Management (Cisco Packet Tracer)

A Cisco Packet Tracer design for **Vic Modern Hotel**, a three-floor hotel network. Each department gets its own VLAN. A router on each floor handles inter-VLAN routing, and OSPF runs across a triangle of serial links between the routers. Every department gets its IP addresses from DHCP, and the routers accept remote management over SSH.

![Network topology](Hotel%20Management.png)

## Topology overview

- **3 × Cisco 2911 routers**, one per floor, all placed in the IT server room
- **3 × Cisco 2960-24TT switches**, one on each floor, carrying that floor's department VLANs
- **Serial DCE links** connecting the three routers to each other in a triangle, so there are redundant paths
- **A PC and a printer in every department**, plus **wireless access points** for laptops and phones

### Router-to-router links

| Link | Network |
|---|---|
| Floor 2 Router ↔ Floor 3 Router | 10.10.10.0/30 |
| Floor 3 Router ↔ Floor 1 Router | 10.10.10.4/30 |
| Floor 2 Router ↔ Floor 1 Router | 10.10.10.8/30 |

### VLANs and subnets

| Floor | Department | VLAN | Network |
|---|---|---|---|
| 1 | Reception | 80 | 192.168.8.0/24 |
| 1 | Store | 70 | 192.168.7.0/24 |
| 1 | Logistics | 60 | 192.168.6.0/24 |
| 2 | Finance | 50 | 192.168.5.0/24 |
| 2 | HR | 40 | 192.168.4.0/24 |
| 2 | Sales / Marketing | 30 | 192.168.3.0/24 |
| 3 | Admin | 20 | 192.168.2.0/24 |
| 3 | IT | 10 | 192.168.1.0/24 |

## Requirements covered

1. Three routers, one for each floor, all housed in the IT server room
2. Routers connected to each other with serial DCE cables
3. Inter-router networks of 10.10.10.0/30, 10.10.10.4/30 and 10.10.10.8/30
4. One switch on each floor
5. Wi-Fi on each floor for laptops and phones
6. A printer in each department
7. A separate VLAN for each department (see table above)
8. **OSPF** as the routing protocol
9. **DHCP** on each router, so every device gets its address dynamically
10. Every device able to reach every other device
11. **SSH** on all routers for remote login
12. A **Test-PC** in the IT department on port `Fa0/1`, used to test remote login
13. **Port security** on the IT switch: only the Test-PC can use `Fa0/1` (sticky MAC learning, violation mode `shutdown`)

## Repository contents

| File | Description |
|---|---|
| `Hotel Network Management.pkt` | Cisco Packet Tracer project file |
| `Hotel Management.png` | Screenshot of the logical topology |
| `Hotel Network Management1.png`, `Hotel Network Management2.png` | The original project brief |
| `Hotel Network Management Notes.docx` | Project notes |
| `instruction Hotel management.txt` | Summary of the requirements |

## Getting started

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer). You'll need a free Cisco Networking Academy account.
2. Clone the repository:
   ```bash
   git clone https://github.com/JohnAshique/hotelManagementNetwork.git
   ```
3. Open `Hotel Network Management.pkt` in Packet Tracer.

## Verifying the setup

Run these commands from any router's CLI:

```
show ip interface brief      ! interface and IP status
show ip ospf neighbor        ! OSPF adjacencies with the other two routers
show ip route                ! routes to all eight VLAN subnets
show ip dhcp binding         ! addresses handed out to hosts
show ip ssh                  ! SSH is enabled
```

Run this one from the IT switch:

```
show port-security interface fa0/1
```

You can also check these from the end devices:

- On a PC, run `ipconfig` in the Command Prompt to confirm it picked up an address in its department's subnet.
- Ping between PCs in different departments and on different floors.
- From the Test-PC, run `ssh -l <username> <router-ip>` to test remote login.

## Skills demonstrated

VLAN segmentation · inter-VLAN routing · OSPF · DHCP · SSH hardening · switch port security · serial WAN links · subnetting
