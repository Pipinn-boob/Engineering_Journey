# Networking Basics

A practical introduction to fundamental computer networking concepts.

## Objective

Learn and document fundamental networking concepts through practical exercises and experiments.

Sections follow the module order of the Cisco Networking Basics *Networking Basics* course, so the notes can be read alongside it.

## Topics

- Network types and components
- Wireless and mobile networks
- The OSI and TCP/IP models
- Network media
- MAC addresses and the access layer
- IP addressing, private and public ranges
- DHCP
- Gateways, NAT, firewalls, port forwarding, VPN
- TCP vs UDP and ports
- DNS
- Basic networking commands

## Contents

1. [Network Types and Components](#1-network-types-and-components)
2. [Wireless and Mobile Networks](#2-wireless-and-mobile-networks)
3. [OSI Model](#3-osi-model)
4. [TCP/IP Model](#4-tcpip-model)
5. [Network Media](#5-network-media)
6. [MAC Addresses](#6-mac-addresses)
7. [The Access Layer and Encapsulation](#7-the-access-layer-and-encapsulation)
8. [IP Addresses](#8-ip-addresses)
9. [Private and Public IP Addresses](#9-private-and-public-ip-addresses)
10. [DHCP](#10-dhcp)
11. [Gateways and NAT](#11-gateways-and-nat)
12. [Firewalls](#12-firewalls)
13. [Port Forwarding](#13-port-forwarding)
14. [VPN (Virtual Private Network)](#14-vpn-virtual-private-network)
15. [TCP vs UDP](#15-tcp-vs-udp)
16. [Ports](#16-ports)
17. [DNS](#17-dns)
18. [Basic Networking Commands](#18-basic-networking-commands)

## 1. Network Types and Components

*Maps to Cisco Networking Basics Modules 1–2.*

### Bandwidth vs Throughput

**Bandwidth** is the theoretical maximum capacity of a network link — how many bits per second it *could* carry, measured in bps, Mbps, or Gbps. **Throughput** is what is *actually* delivered in real conditions.

Throughput is almost always lower than bandwidth because of traffic from other users, device load, the medium used, distance-related signal degradation, and the encoding overhead of the protocols themselves.

### Network Types

| Type | Scope | Typical technology |
| ---- | ----- | ------------------ |
| PAN (Personal Area Network) | A few metres around a person | Bluetooth |
| LAN (Local Area Network) | A home, office, or building | Ethernet, Wi-Fi |
| WLAN (Wireless LAN) | A LAN built on Wi-Fi | 802.11 access points |
| MAN (Metropolitan Area Network) | A city or campus | Fiber links between sites |
| WAN (Wide Area Network) | Regions, countries, continents | Leased lines, ISP backbones |

The Internet is not one network — it is a worldwide **network of networks** that agree to exchange traffic using the same protocols.

### Topologies

- **Star** — every device connects to a central switch. The most common LAN design: one cable failure affects one device.
- **Bus** — all devices share one backbone cable. Legacy; a single break breaks everything.
- **Ring** — data passes device to device in a loop. Mostly seen in older or specialized protocols.
- **Mesh** — devices interconnect with many redundant paths. Expensive, but resilient; used in WAN cores and mesh Wi-Fi.
- **Hybrid** — real networks are almost always combinations.

### Clients, Servers, and Devices

A **client** requests a service and a **server** provides it: a browser requests a web page from a web server, an email app talks to a mail server. In **peer-to-peer** setups every device plays both roles — fine for small networks, harder to manage at scale.

- **End devices** (hosts) are where data originates or is consumed: PCs, phones, printers, servers. Each connects through a **network interface card (NIC)**.
- **Intermediary devices** carry the data on its way: switches (forward frames), routers (route packets), access points (bridge Wi-Fi to wired), modems (convert between media signals), firewalls (filter traffic).

### ISP Connection Options

| Option | Medium | Notes |
| ------ | ------ | ----- |
| DSL | Telephone lines | Uses existing copper; speeds fall with distance from the exchange |
| Cable | TV coaxial cable | Shared bandwidth with neighbourhood |
| Fiber (FTTH) | Optical fiber | Fastest and most future-proof; growing in Kenya |
| Cellular | 4G / 5G radio | Mobile and fixed-wireless access |
| Satellite | Radio | Covers remote areas; higher latency |
| Leased line | Fiber/copper | Dedicated symmetric bandwidth for businesses |

Consumer connections are usually **asymmetric**: download bandwidth is much larger than upload.

### Key Points

- Bandwidth is the ceiling; throughput is the reality.
- LAN = local, WAN = wide; the Internet connects WANs and LANs together.
- Star topology around a central switch dominates modern LANs.
- End devices produce and consume data; intermediary devices move it.
- ISPs sell access to the Internet through DSL, cable, fiber, cellular, or satellite.

## 2. Wireless and Mobile Networks

*Maps to Cisco Networking Basics Modules 3–4.*

### Wi-Fi Standards (IEEE 802.11)

| Standard | Marketing name | Band(s) | Theoretical max rate |
| -------- | -------------- | ------- | -------------------- |
| 802.11b | — | 2.4 GHz | 11 Mbps |
| 802.11a | — | 5 GHz | 54 Mbps |
| 802.11g | — | 2.4 GHz | 54 Mbps |
| 802.11n | Wi-Fi 4 | 2.4 + 5 GHz | 600 Mbps |
| 802.11ac | Wi-Fi 5 | 5 GHz | ~3.5 Gbps |
| 802.11ax | Wi-Fi 6 / 6E | 2.4 + 5 (+ 6) GHz | ~9.6 Gbps |

These are theoretical maximums under ideal conditions; real throughput is much lower. Newer standards mainly add capacity, stability, and efficiency in crowded environments.

### Frequency Bands

- **2.4 GHz** — longer range and better wall penetration, but only a few non-overlapping channels and heavy interference (microwaves, Bluetooth, neighbours).
- **5 GHz** — faster with many more channels, but shorter range.
- **6 GHz** (Wi-Fi 6E) — newest, cleanest spectrum; only usable by newer devices.

Access points divide each band into channels; overlapping channels cause interference, so neighbouring APs should use different, non-overlapping ones.

### SSID, Roaming, and Security

- The **SSID** is the network name an access point broadcasts. Devices discover networks by listening for SSID beacons.
- **Roaming** — devices switch between access points that share the same network name as you move around.
- Wireless security progressed through **WEP** (broken, do not use), **WPA** (stopgap), **WPA2** (AES encryption — still the common minimum), and **WPA3** (current best: stronger handshake, forward secrecy).
- Open networks (no password) encrypt nothing: assume anyone nearby can read the traffic — use HTTPS, or a VPN ([§14](#14-vpn-virtual-private-network)).

### Mobile Networks

Mobile devices communicate with cellular towers (3G → 4G LTE → 5G), handing over between towers while moving. The carrier's core network connects to the Internet. **Tethering/hotspot** mode shares a phone's cellular connection over Wi-Fi with other devices.

### Building and Securing a Home Network

1. Connect the modem (or fiber gateway) to the router.
2. Change the default administrator password immediately.
3. Use WPA2 or WPA3 with a strong, unique Wi-Fi passphrase.
4. Update the router firmware regularly.
5. Disable WPS (push-button pairing) — it is brute-forceable.
6. Set up a guest network for visitors, isolated from your devices.
7. Place the router centrally and away from obstructions; connect devices and verify.

### Key Points

- Wi-Fi is the 802.11 family; newer letters add efficiency as much as speed.
- 2.4 GHz trades speed for range; 5/6 GHz trade range for capacity.
- WPA2 is the minimum acceptable security; WPA3 is the target.
- Cellular networks hand over between towers; tethering shares that link.
- A secure home network is mostly about changing defaults and strong encryption.

## 3. OSI Model

*Maps to Cisco Networking Basics Module 5 (Communication Principles).*

The OSI (Open Systems Interconnection) model describes how network communication is organized into seven layers.

### Layer 1 (Physical Layer)

Responsible for transmitting raw bits (0s and 1s) and defining how data travels through the physical medium.

Examples:

- Ethernet cables
- Fibre optic cables
- Wi-Fi radio signals
- Network Interface Card (NIC)
- Hubs

#### Key Points

- No MAC addresses or IP addresses are used at this layer.
- If the physical connection fails (e.g., an unplugged cable), communication cannot occur.
- The NIC converts digital data into electrical, optical, or radio signals and vice versa.

### Layer 2 (Data Link Layer)

Provides communication between devices on the same local network (LAN). Uses MAC addresses to identify devices.

Examples:

- Ethernet
- Switches
- ARP
- MAC addresses

#### Key Points

- Data is transmitted as Ethernet frames.
- Switches learn MAC addresses by observing the source MAC address of incoming frames.
- If the destination MAC address is unknown, the switch floods the frame to all ports except the incoming port.
- Switches forward frames based on MAC addresses.
- MAC table entries are automatically removed after a period of inactivity (MAC aging).

### Layer 3 (Network Layer)

The network layer is responsible for delivering packets between different networks. It uses IP addresses to identify devices and to choose the best path to the destination.

Functions:

- Uses IP addresses to identify devices on different networks.
- Determines whether the destination is on the local network or a remote network.
- Chooses the best path for packets to travel.
- Forwards packets between different networks.
- Uses routing tables to determine the next hop.

#### Key Points

- Routers operate at Layer 3 because they make forwarding decisions using IP addresses.
- Your PC is the first device to determine whether the destination is local or remote by comparing the destination IP with its subnet mask.
- If the destination is on another network, your PC sends the frame to the default gateway.
- Before sending the frame, ARP is used (if necessary) to obtain the MAC address of the default gateway.
- The router removes the Ethernet frame, reads the IP packet, and forwards it to the next network.

### Layer 4 (Transport Layer)

Responsible for end-to-end communication between devices. It ensures that data is delivered reliably when required and divides large amounts of data into smaller segments for transmission.

Protocols:

- TCP
- UDP

Functions:

- Segments large data into small pieces.
- Reassembles data at the receiving device.
- Provides reliable or fast data transmission.
- Detects lost segments and retransmits them (TCP).
- Ensures data arrives in the correct order (TCP).

#### TCP

Characteristics:

- Connection-oriented.
- Reliable.
- Acknowledges received data.
- Retransmits lost segments.
- Ensures data arrives in order.

Examples:

- File downloads
- Web browsing (HTTP/HTTPS)
- Email
- Messaging applications

#### UDP

Characteristics:

- Connectionless.
- Faster than TCP.
- Does not retransmit lost data.
- No guarantee of delivery or order.

Examples:

- Live video streaming
- Voice calls
- Online gaming
- Video conferencing

#### Key Points

- TCP prioritizes reliability over speed.
- UDP prioritizes speed over reliability.
- Large files are divided into smaller segments before transmission.
- TCP retransmits only the missing segments instead of restarting the entire transfer.

### Layer 5 (Session Layer)

The session layer is responsible for establishing, managing, and terminating communication sessions between applications.

Functions:

- Establishes communication sessions.
- Maintains active communication between devices.
- Terminates communication between applications.
- Helps recover interrupted sessions when possible.

Examples:

- Video conferencing (Zoom, Microsoft Teams)
- Remote desktop sessions
- Database connections

#### Key Points

- Responsible for the beginning, maintenance, and end of a communication session.
- Keeps communication organized between two applications.
- Manages long-running communication such as video calls or large file transfers.

### Layer 6 (Presentation Layer)

Responsible for formatting, translating, encrypting, decrypting, compressing, and decompressing data so that it can be correctly understood by the receiving device.

Functions:

- Encrypts data before transmission.
- Decrypts received data.
- Compresses data to reduce its size.
- Decompresses received data.
- Translates data into a format understood by the receiving application.

Examples:

- SSL/TLS encryption
- HTTPS encryption
- JPEG image compression
- MP3 audio compression
- MPEG video compression

### Layer 7 (Application Layer)

The closest layer to the user; it provides network services that allow applications to communicate over a network.

Protocols:

- HTTP (HyperText Transfer Protocol)
- HTTPS (HTTP Secure)
- DNS (Domain Name System)
- DHCP (Dynamic Host Configuration Protocol)
- FTP (File Transfer Protocol)
- SMTP (Simple Mail Transfer Protocol)

Functions:

- Provides network services to applications.
- Allows users to access network resources.
- Handles communication between software applications.
- Provides services such as web browsing, email, file transfer, and name resolution.

Examples:

- Opening a website using HTTPS.
- Sending an email using SMTP.
- Resolving a domain name using DNS.
- Automatically receiving an IP address using DHCP.

#### Key Points

- The application layer does not move packets or choose routes.
- It provides services that applications use to communicate.
- Protocols like DNS, HTTP, and DHCP operate at this layer.
- Lower layers handle the actual transmission of data.

## 4. TCP/IP Model

*Maps to Cisco Networking Basics Module 5 (Communication Principles).*

The TCP/IP model is the networking model used on the Internet. It groups networking functions into four layers.

Layers:

1. Application
2. Transport
3. Internet
4. Network Access

### Layer Responsibilities

#### Application Layer

Provides networking services to applications. Combines the OSI Application, Presentation, and Session layers.

Examples:

- HTTP
- HTTPS
- DNS
- DHCP
- FTP
- SMTP

#### Transport Layer

Provides end-to-end communication. Segments and reassembles data. Ensures reliable or fast transmission.

Protocols:

- TCP
- UDP

#### Internet Layer

Uses IP addresses. Routes packets between different networks. Determines the best path for packets.

Protocols:

- IP
- ICMP

#### Network Access Layer

Handles communication on the local network. Uses MAC addresses. Transmits bits through the physical medium.

Examples:

- Ethernet
- Wi-Fi
- Switches
- NICs

### Mapping the OSI and TCP/IP layers

| # | OSI layer | TCP/IP layer | PDUs and examples |
| - | --------- | ------------ | ----------------- |
| 7–5 | Application · Presentation · Session | Application | data — HTTP(S), DNS, DHCP, TLS |
| 4 | Transport | Transport | segments — TCP, UDP |
| 3 | Network | Internet | packets — IP, ICMP |
| 2 | Data Link | Network Access | frames — Ethernet, ARP |
| 1 | Physical | Network Access | bits — cables, radio |

The pair people most often mix up: the **Internet layer** handles logical addressing and routing — which network a packet belongs to and the next hop toward it — while the **Transport layer** handles end-to-end delivery *between applications* (reliability and port numbers). An IP packet's addresses stay (mostly) unchanged from source to destination, but the frame's MAC addresses are rewritten at every hop.

### Key Points

- The TCP/IP model has 4 layers.
- It is the model used by the Internet.
- The OSI model has 7 layers and is mainly used as a reference model.
- The TCP/IP Application layer combines the OSI Application, Presentation, and Session layers.
- The TCP/IP Network Access layer combines the OSI Data Link and Physical layers.

## 5. Network Media

*Maps to Cisco Networking Basics Module 6.*

Media are chosen by balancing distance, cost, bandwidth, immunity to interference, and installation effort.

### Copper (Twisted Pair)

- **UTP (unshielded twisted pair)** is the standard LAN medium: four twisted wire pairs in an RJ-45 connector. Twisting cancels much of the crosstalk and electromagnetic interference (EMI).
- Categories: Cat5e (1 Gbps), Cat6 (10 Gbps up to ~55 m), Cat6a (10 Gbps at 100 m). The standard Ethernet channel length is **100 metres**.
- **STP** adds shielding for electrically noisy environments.
- Signals weaken over distance (**attenuation**), which is what the length limit protects against.

### Fiber Optic

- Transmits light pulses through a glass core — immune to EMI, no crosstalk, and the highest bandwidth over the longest distances.
- **Single-mode fiber** uses a laser and carries signals for kilometres (ISP and backbone links).
- **Multi-mode fiber** uses cheaper light sources for in-building runs (hundreds of metres).
- Costs more per metre and needs skilled termination — that is the trade-off.

### Coaxial

A central conductor surrounded by shielding — better noise immunity than UTP. Famous for cable TV, still used for cable Internet connections.

### Wireless Media

The air itself: convenient and installation-free, but a **shared** medium subject to interference and eavesdropping — the convenience-versus-security trade-off discussed in [§2](#2-wireless-and-mobile-networks).

### Comparison

| Medium | Typical speed | Distance | EMI immunity | Relative cost | Main use |
| ------ | ------------- | -------- | ------------ | ------------- | -------- |
| UTP copper | 1–10 Gbps | 100 m | Low–medium | Low | Office/home LAN |
| Fiber | 10 Gbps–Tbps | Hundreds of metres to km | Complete | High | Backbones, ISP, data centres |
| Coax | Moderate | Hundreds of metres | Medium | Medium | Cable Internet |
| Wireless | 1–10 Gbps (shared) | ~50–100 m indoors | Low | Low | Mobility, last metres |

### Duplex

- **Half duplex** — send or receive, one direction at a time (old hubs; collisions were the problem).
- **Full duplex** — both directions simultaneously, the norm with switches; ports **auto-negotiate** the best common speed and duplex.

### Key Points

- UTP twisted pairs + RJ-45 + 100 m channel = the default LAN recipe.
- Fiber wins on bandwidth, distance, and EMI immunity; it costs more.
- Wireless trades security and stability for mobility.
- Full duplex removed collisions from modern switched networks.

## 6. MAC Addresses

*Maps to Cisco Networking Basics Modules 7 and 13 (frames and ARP).*

A MAC (Media Access Control) address is a link-layer address associated with a network interface.

Example: `1A-2B-3C-4D-5E-6F`

Unlike an IP address, which is used for logical addressing and routing, a MAC address is used for delivering frames within the local network segment.

## 7. The Access Layer and Encapsulation

*Maps to Cisco Networking Basics Modules 5 and 7.*

### The Access Layer

The access layer is where devices physically join the network: switches and access points connecting end devices through their **NICs**. Ethernet (IEEE 802.3) dominates wired access; Wi-Fi (802.11, [§2](#2-wireless-and-mobile-networks)) dominates wireless. Devices are identified on this layer by MAC address ([§6](#6-mac-addresses)).

### The Ethernet Frame

Data on a wired LAN travels inside Ethernet frames:

| Field | Size | Purpose |
| ----- | ---- | ------- |
| Preamble + Start-of-Frame | 8 bytes | Synchronise the receiver |
| Destination MAC | 6 bytes | Who should receive the frame |
| Source MAC | 6 bytes | Who sent it (how switches learn, [§3](#3-osi-model)) |
| Type | 2 bytes | What is inside — e.g. `0x0800` IPv4, `0x86DD` IPv6 |
| Data (payload) | 46–1500 bytes | The encapsulated packet |
| FCS (Frame Check Sequence) | 4 bytes | CRC checksum for error detection |

The payload limit (1500 bytes) is the **MTU**. A frame whose FCS check fails is discarded — the receiver never forwards corrupted data.

### Encapsulation: How Data Travels Down the Layers

Each OSI/TCP-IP layer wraps the data from the layer above with its own header (and the data link layer adds a trailer too):

1. **Application** — the data itself (e.g. an HTTP request).
2. **Transport** — adds a TCP/UDP header: ports, sequence numbers → **segment**.
3. **Network** — adds an IP header: source/destination IP → **packet**.
4. **Data Link** — adds an Ethernet frame header and FCS trailer → **frame**.
5. **Physical** — transmits the frame as **bits** (electrical, light, or radio).

The receiving device performs the same steps in reverse (**de-encapsulation**): each layer reads and removes only its own header before passing the payload up. This is why layer roles stay cleanly separated — and why the frame's MAC addresses change hop by hop while the packet's IP addresses survive the whole journey ([§4](#4-tcpip-model)).

### Standards Organizations

Networking works because vendors agree on standards:

| Organization | Known for |
| ------------ | --------- |
| **IEEE** | 802.3 Ethernet, 802.11 Wi-Fi standards |
| **IETF** | Internet RFCs — TCP/IP, HTTP, DNS protocols |
| **ISO** | The OSI reference model |
| **ITU-T** | Telecommunications and encoding standards |
| **IANA / ICANN** | IP address allocation, domain and DNS coordination |

### Key Points

- The access layer is the doorway: NICs, switches, and access points speaking Ethernet and Wi-Fi.
- The Ethernet frame carries MAC addresses, a type field, up to 1500 bytes of payload, and an FCS that guards integrity.
- Encapsulation names the data unit after each layer: segment → packet → frame → bits.
- Each layer on the receiving side removes exactly the header its peer added.
- IEEE, IETF, ISO, ITU, and IANA make multivendor interoperability possible.

## 8. IP Addresses

*Maps to Cisco Networking Basics Module 8 (The Internet Protocol) and Module 10 (IPv6 Addressing Formats and Rules).*

An IP address is a logical address used to identify a device on a network.

### IPv4

IPv4 addresses contain 32 bits and are commonly written as four decimal numbers separated by periods.

Example: `192.168.1.10`

### IPv6

IPv6 uses 128 bits and was introduced to provide a much larger address space than IPv4. Addresses are written as eight groups of four hexadecimal digits (hextets, 16 bits each) separated by colons.

Full form: `2001:0db8:0000:0000:0000:0000:0000:0001`

Two rules shorten an address:

1. **Drop leading zeros** in any hextet: `0db8` becomes `db8`.
2. **Replace the longest run of consecutive all-zero hextets with a double colon** — used at most once per address, otherwise the compressed form would be ambiguous.

Compressed: `2001:db8::1`

The standard prefix length for an IPv6 subnet is `/64` — the first 64 bits identify the network, the last 64 bits identify the interface. Unlike IPv4, IPv6 has no broadcast address; multicast takes that role.

Common IPv6 address types:

| Type | Range | Purpose |
| ---- | ----- | ------- |
| Global unicast | `2000::/3` | Public, Internet-routable — the IPv6 equivalent of a public IPv4 address |
| Unique local | `FC00::/7` | Private inside an organization — the IPv6 equivalent of the RFC 1918 ranges in [§9](#9-private-and-public-ip-addresses) |
| Link-local | `FE80::/10` | Auto-configured on every interface, valid only on the local link |
| Multicast | `FF00::/8` | One-to-many delivery |

### Subnet Mask

A subnet mask determines which part of an IPv4 address represents the network and which part represents the host.

For example:

- IP address: `192.168.100.107`
- Subnet mask: `255.255.255.0`
- Network: `192.168.100.0/24`
- Host: `107`

Devices such as `192.168.100.25` are on the same /24 network, while `192.168.101.25` is on a different network.

## 9. Private and Public IP Addresses

*Maps to Cisco Networking Basics Module 9 (IPv4 and Network Segmentation).*

IP addresses are divided into private and public addresses based on where they are used.

### Private IP Addresses

Private IP addresses are used inside local networks and are not routable on the Internet.

Private IPv4 ranges:

- `10.0.0.0` – `10.255.255.255`
- `172.16.0.0` – `172.31.255.255`
- `192.168.0.0` – `192.168.255.255`

### Public IP Addresses

Public IP addresses are globally unique and are assigned by Internet Service Providers (ISPs). They allow communication over the Internet.

### Key Differences

| Private IP | Public IP |
| ---------- | --------- |
| Used inside local networks | Used on the Internet |
| Cannot be reached directly from the Internet | Can be reached over the Internet |
| Reused by many different networks | Globally unique |
| Works together with NAT ([§11](#11-gateways-and-nat)) | Assigned by an ISP |

### Key Points

- Devices inside a LAN use private IP addresses.
- Routers use NAT to translate private IP addresses into a public IP address.
- Multiple devices can share one public IP address through NAT.

### Network Segmentation

Segmentation divides one large network into smaller subnets, each its own broadcast domain, joined by routers. Module 9 pairs the address scopes above with the reasons for doing it:

- **Broadcast containment** — in a flat network every host hears every broadcast; smaller subnets shrink that overhead.
- **Security** — traffic between segments can be filtered at the router, so a guest or IoT segment cannot reach other hosts directly.
- **Performance and management** — segments reflect real structure (floors, departments, functions) and problems stay local to one segment.

The subnet mask does the dividing: shortening the prefix length per subnet carves the host space into more, smaller subnets. The [subnet calculator project](../projects/subnet-calculator/README.md) automates exactly this arithmetic.

Boundary trap: the private range `172.16.0.0/12` ends at `172.31.255.255`. An address like `172.32.0.1` is **public** — the second octet must fall between 16 and 31 for the address to be private.

## 10. DHCP

*Maps to Cisco Networking Basics Module 11 (Dynamic Addressing with DHCP).*

DHCP (Dynamic Host Configuration Protocol) automatically provides network configuration to devices when they join a network.

### Functions

- Assigns IP addresses automatically.
- Assigns subnet masks.
- Provides the default gateway address.
- Provides DNS server addresses.
- Prevents IP address conflicts.

### Key Points

- A DHCP server automatically configures devices on a network.
- In most home networks, the router acts as the DHCP server.
- Devices request an IP address when they connect to the network.
- DHCP reduces manual configuration and minimizes configuration errors.

### Information Provided by DHCP

- IP address
- Subnet mask
- Default gateway
- DNS server address

### Benefits

- Automatic network configuration.
- Prevents duplicate IP addresses.
- Simplifies network administration.
- Allows devices to join the network quickly.

### The DHCP DORA Process

The DHCP process follows four steps, commonly remembered as DORA.

#### 1. Discover

The client broadcasts a DHCP Discover message to locate a DHCP server.

#### 2. Offer

The DHCP server offers an available IP address and other network configuration information.

#### 3. Request

The client requests to use the offered IP address.

#### 4. Acknowledge

The DHCP server confirms the assignment and provides:

- IP address
- Subnet mask
- Default gateway
- DNS server

### DHCP Lease

A DHCP lease is the amount of time a device is allowed to use an assigned IP address.

#### Key Points

- DHCP assigns IP addresses for a limited period called a lease.
- A device usually keeps getting the same IP address while the lease is valid.
- When reconnecting to the same network before the lease expires, the device will usually receive the same IP address.
- After the lease expires, the DHCP server may assign the IP address to another device.

## 11. Gateways and NAT

*Maps to Cisco Networking Basics Module 12 (Gateways to Other Networks).*

The default gateway is the router a device sends traffic to when the destination is outside the local network. When that traffic heads to the Internet, the gateway performs **Network Address Translation (NAT)** — translating private IP addresses into public ones.

### Functions

- Translates private IP addresses into public IP addresses.
- Allows multiple devices to share one public IP address.
- Conserves public IPv4 addresses.
- Maintains a NAT table to keep track of active connections.
- Translates incoming packets back to the correct private device.

### Key Points

- Devices inside a local network use private IP addresses ([§9](#9-private-and-public-ip-addresses)).
- The Internet only sees the router's public IP address.
- The router replaces the private source IP with its public IP before sending the packets to the Internet.
- The router uses a NAT table to determine which internal device should receive returning packets.
- NAT helps conserve the limited number of available IPv4 public addresses.

### Example

A laptop with the private IP address `192.168.100.107` sends a request to Google.

```text
Before NAT:
 Source IP: 192.168.100.107

After NAT:
 Source IP: 203.0.113.50
```

Google responds to the router's public IP address, and the router uses its NAT table to forward the response to the correct device on the local network.

(The public IP used here, `203.0.113.50`, comes from a range reserved for documentation examples, so no real address is shown.)

### NAT and Security

NAT only forwards incoming packets if they match an existing entry in the NAT table. Packets that do not match any entry in the NAT table are dropped. This prevents most unsolicited connections from reaching devices on the local network.

NAT provides a basic level of protection, but it is not a replacement for a [firewall](#12-firewalls). A firewall applies security rules to determine whether traffic should be allowed or blocked.

## 12. Firewalls

*Extends the gateway and security material of Module 12.*

A firewall is a security system that monitors and controls incoming and outgoing network traffic according to predefined rules.

### Functions

- Allows legitimate traffic.
- Blocks unauthorized traffic.
- Protects devices from unsolicited connections.
- Works together with NAT to improve network security.

### Key Points

- Knowing a router's public IP address does not automatically allow access to devices inside the network.
- NAT forwards only traffic that matches an existing NAT table entry ([§11](#11-gateways-and-nat)).
- A firewall applies rules to determine whether traffic should be allowed or blocked.
- Outbound connections initiated by devices inside the network are generally allowed, and their replies are permitted.
- Unsolicited inbound connections are typically blocked unless explicitly allowed (for example, through [port forwarding](#13-port-forwarding) or firewall rules).

## 13. Port Forwarding

*Extends Module 12 — directing inbound traffic through the gateway.*

Port forwarding is a router feature that directs incoming traffic on a specific port to a specific device on the local network.

### Functions

- Allows external devices to access services hosted inside a private network.
- Works together with NAT to direct incoming traffic.
- Enables hosting of websites, game servers, security cameras, and other network services.

### Key Points

- Without port forwarding, unsolicited incoming traffic is usually dropped ([§11](#11-gateways-and-nat)).
- A port forwarding rule tells the router which private IP address should receive traffic arriving on a specific port.
- After the internal device responds, NAT tracks the ongoing connection.

### Example

| Public Port | Forward To |
| ----------- | ---------- |
| 80 (HTTP) | `192.168.100.107:80` |
| 443 (HTTPS) | `192.168.100.107:443` |
| 25565 (Minecraft) | `192.168.100.107:25565` |

### Port Forwarding with Multiple Devices

A router cannot normally forward the same public IP and public port combination to two different internal devices, because the destination would be ambiguous. Different external ports can be used to reach different internal devices.

#### Example

```text
Public Port 80
 ↓
192.168.100.107:80

Public Port 8080
 ↓
192.168.100.120:80
```

### External and Internal Ports

A port forwarding rule can map an external/public port to a different internal port.

```text
Public IP:8080
 ↓
 Router
 ↓
192.168.100.120:80
```

The external port identifies the incoming connection, while the internal port identifies the service on the destination device.

### Port Forwarding and Unsolicited Traffic

Without a port-forwarding rule, an unsolicited incoming connection normally has no internal destination. For example:

```text
Public:2222
 ↓
 Router
 ↓
❌ No forwarding rule
 ↓
Packet dropped
```

A configured rule provides the destination:

```text
Public:2222
 ↓
192.168.100.120:22
```

## 14. VPN (Virtual Private Network)

*Extends Module 12 — encrypted tunnels beyond the gateway.*

A VPN creates an encrypted tunnel between a device and a VPN server.

**Without a VPN:**

```text
Laptop → Router/NAT → ISP → Internet → Website
```

**With a VPN:**

```text
Laptop → Router/NAT → VPN Server → Internet → Website
```

The VPN server then forwards the traffic to the destination website.

### 14.1 Functions of a VPN

- Encrypts traffic between the device and the VPN server.
- Prevents the local network from seeing the contents of the VPN tunnel.
- Prevents the ISP from seeing the contents of the VPN tunnel.
- Makes the VPN server's public IP appear as the source of Internet traffic to websites.

### 14.2 VPN and IP Addresses

Example:

| Device | IP Address |
| ------ | ---------- |
| Laptop | `192.168.1.20` |
| Router public IP | `203.0.113.50` |
| VPN server | A public IP assigned to the VPN server |

When connected to the VPN, a website generally sees the **VPN server's public IP**, not the router's public IP.

---

### 14.3 VPN Kill Switch

A VPN kill switch blocks Internet traffic if the VPN connection unexpectedly disconnects. This prevents traffic from automatically falling back to the normal Internet connection.

#### Example

```text
VPN connected:
Laptop → 🔒 VPN tunnel → VPN Server → Internet

VPN disconnected:
Laptop → ❌ Internet traffic blocked
```

---

### 14.4 Important Limitation

A VPN does not provide complete anonymity. The VPN provider can potentially see or log certain information about the connection, depending on the provider, VPN protocol, and configuration.

---

### 14.5 Key Points

- VPN = Virtual Private Network.
- The device creates an encrypted tunnel to a VPN server.
- The ISP can generally see the VPN connection but not the contents of the encrypted tunnel.
- Websites generally see the VPN server's public IP.
- A VPN kill switch can block traffic when the VPN disconnects.
- A VPN does not make a user completely anonymous.

## 15. TCP vs UDP

*Maps to Cisco Networking Basics Module 15 (TCP and UDP).*

TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are transport-layer protocols ([§3](#3-osi-model), Layer 4).

### TCP

TCP establishes a connection and provides reliable, ordered delivery of data. Lost data can be retransmitted.

Common uses:

- Web browsing
- File transfers
- SSH

### UDP

UDP sends data without establishing a connection and does not guarantee delivery or ordering. It has lower overhead and is useful when low latency is more important than perfect delivery.

Common uses:

- Online gaming
- Live audio/video
- DNS queries

### Key Difference

TCP prioritizes reliability, while UDP often prioritizes speed and low latency.

## 16. Ports

*Maps to Cisco Networking Basics Module 15 (port numbers).*

Ports are logical communication endpoints that allow multiple applications on the same device to communicate over a network simultaneously.

### Functions

- Identify the destination application on a device.
- Allow multiple network applications to run at the same time.
- Work together with IP addresses to deliver data to the correct application.

### Key Points

- An IP address identifies a device running on the network ([§8](#8-ip-addresses)).
- A port number identifies an application or service running on that device.
- The operating system reads the destination port and delivers the data to the correct application.
- Switches use MAC addresses ([§6](#6-mac-addresses)).
- Routers use IP addresses.
- Operating systems use port numbers.

## 17. DNS

*Maps to Cisco Networking Basics Module 16 (Application Layer Services).*

DNS (Domain Name System) translates human-readable domain names into IP addresses that computers use to communicate.

For example: `google.com` → the IP address of a Google server.

DNS makes it easier for people to access Internet services without having to remember numerical IP addresses.

## 18. Basic Networking Commands

*Maps to Cisco Networking Basics Module 17 (Network Testing Utilities).*

### ping

The `ping` command tests network reachability and measures round-trip time (RTT).

Example:

```bash
ping 8.8.8.8
```

The results show whether replies were received, packet loss, and the minimum, maximum, and average round-trip times.

Ping uses ICMP, not TCP or UDP.

### tracert / traceroute

The `tracert` (Windows) and `traceroute` (Linux/macOS) commands show the path that packets take from a computer to a destination.

Example:

```bash
tracert 8.8.8.8 # Windows
traceroute 8.8.8.8 # Linux / macOS
```

Each numbered line represents a hop (a router or network device that forwards the packet).

Traceroute is useful for:

- Identifying where delays occur.
- Seeing the path packets take across networks.
- Troubleshooting connectivity issues.

### ipconfig / ip addr

Displays the local IP configuration, such as the IP address, subnet mask, and default gateway.

```bash
ipconfig # Windows
ip addr # Linux
```

### nslookup

Queries DNS to find the IP address associated with a domain name ([§17](#17-dns)).

```bash
nslookup google.com
```

### arp

Displays the ARP table, which maps IP addresses to MAC addresses on the local network ([§6](#6-mac-addresses)).

```bash
arp -a
```

### netstat

Displays active network connections and listening ports.

```bash
netstat -an
```
