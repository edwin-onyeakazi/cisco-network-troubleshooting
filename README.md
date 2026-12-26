# DHCP Relay and Network Troubleshooting — Cisco Packet Tracer

**Author:** Edwin Ndubuisi Onyeakazi  
**Date:** 23 September 2026  
**Context:** Cybersecurity training lab in a simulated environment

## Objective
Configure and verify DHCP relay across two separate IPv4 networks. Investigate DHCP and connectivity failures, then validate the resulting client configurations.

## Topology and addressing
Site A contains a DHCP server on the 10.0.0.0/8 network. Site B contains three DHCP clients connected through a switch on the 172.16.0.0/16 network. A router connects the two simulated networks and acts as the relay.

| Device | IPv4 address | Role |
|---|---|---|
| DHCP server | 10.0.0.2 | Site A server |
| Router – Site A | 10.0.0.1 | Server-side interface |
| Router – Site B | 172.16.0.1 | Client gateway and relay |
| Client 1 | 172.16.0.5 | DHCP client |
| Client 2 | 172.16.0.6 | DHCP client |
| Client 3 | 172.16.0.4 | DHCP client |

## Methodology and troubleshooting
1. Enabled DHCP on the server and configured the Site B pool, siteBPool, for 172.16.0.0/16 with gateway 172.16.0.1.
2. Reviewed the router Ethernet interfaces and DHCP relay configuration.
3. During initial configuration, clients reported DHCP request failures and one early server connectivity test failed. An intermediate interface check showed Site B up/up and Site A up/down.
4. Checked router interfaces and DHCP settings, corrected the configuration and connectivity, and repeated client DHCP and connectivity tests.

## Verification results

| Test | Observed result |
|---|---|
| Client 1 DHCP | 172.16.0.5 — successful |
| Client 2 DHCP | 172.16.0.6 — successful |
| Client 3 DHCP | 172.16.0.4 — successful |
| Client 2 → Site B gateway | 4/4 replies, 0% packet loss |
| Client 2 → DHCP server | 4/4 replies, 0% packet loss |

All three clients obtained valid IPv4 addresses, and Client 2 successfully communicated with both the gateway and DHCP server. These results demonstrate working DHCP relay and connectivity within the tested IPv4 scope; they do not establish broader network security or IPv6/DNS functionality.

## Lessons learned
- Use interface status and DHCP configuration checks to narrow down connectivity failures.
- Validate actual address allocation and routed connectivity rather than relying on configuration alone.
- Record intermediate failures and final results separately to support evidence-based troubleshooting.

## Supporting evidence
The proofread Word report contains six authentic Packet Tracer screenshots: the topology, an intermediate router interface check, three successful DHCP allocations and both ping tests. The Word report, original screenshots and Packet Tracer file are not yet attached to this repository.

[LinkedIn profile](https://www.linkedin.com/in/edwin-onyeakazi/)
