# Labs

Labs turn the notes into evidence: each one pairs a capture or topology with
a short written analysis. A lab is not finished until somebody else could
reproduce it from its README alone.

## Wireshark series

| Lab | Proves | Notes section | Status |
| --- | ------ | ------------- | ------ |
| DNS resolution | how a name becomes an IP address | §17 | Planned |
| DHCP DORA handshake | the four packets that configure a device | §10 | Planned |
| TCP three-way handshake | how a connection is established | §15 | Planned |
| ARP in action | IP ↔ MAC resolution on the LAN | §6, §3 | Planned |
| HTTP vs HTTPS | what encryption actually hides | §3 (Layer 6) | Planned |

## Packet Tracer series

| Lab | Skill | Notes section | Status |
| --- | ----- | ------------- | ------ |
| First topology + ping | addressing and reachability | §8, §18 | Planned |
| VLANs and a switch | segmenting a LAN | §3 (Layer 2) | Planned |
| Inter-VLAN routing (router-on-a-stick) | routing between VLANs | §3 (Layer 3) | Planned |
| OSPF between routers | dynamic routing | §3 (Layer 3) | Planned |
| NAT overload + port forwarding | exactly what §10 and §15 describe | §11, §13 | Planned |
| ACLs | filtering traffic | §12 | Planned |

## Conventions

- One folder per lab (`labs/wireshark/dns-resolution/`) with its own README:
  objective → steps → observations → what I learned.
- Keep packet captures under ~5 MB before committing; prefer screenshots
  plus the written analysis.
- Capture only on a network I own or control — my own laptop and router,
  or a lab built for the purpose.
