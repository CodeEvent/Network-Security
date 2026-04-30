# ARP Poisoning & Man-in-the-Middle Attack

> **Module:** COMP10014 — Network Security | University of the West of Scotland  
> **Topic:** Layer-2 ARP Spoofing, MITM Traffic Interception, Detection with Arpwatch

---

## Objective

Demonstrate a full ARP poisoning attack lifecycle — setup, execution, traffic capture, and detection — using a three-VM lab environment (Client, Server, Attacker).

---

## Tools Used

| Tool | Version | Role |
|------|---------|------|
| Ettercap | 0.8.3 | ARP poisoning & MITM engine |
| tcpdump | — | Packet capture and HTTP traffic analysis |
| Arpwatch | — | ARP change monitoring and attack detection |
| Apache2 | 2.4.41 | HTTP web server on Server VM |
| VirtualBox | — | Virtualised lab network (NAT + internal) |

---

## Lab Environment

```
[Client VM]  10.0.1.2  ←→  [Router / GW]  10.0.1.1
[Server VM]  10.0.2.2  (Apache HTTP server)
[Attacker VM]          (Ettercap, tcpdump, Arpwatch)
```

---

## Methodology

### Phase 1 — Baseline Connectivity
- Deployed Apache2 on the Server VM and verified HTTP access from the Client VM via Firefox.
- Confirmed Attacker VM had no visibility of Client-Server HTTP traffic (not yet in MITM position).

### Phase 2 — ARP Poisoning Attack
- Installed Ettercap (graphical) on the Attacker VM.
- Performed a host scan: Ettercap broadcast ARP requests across the subnet, discovering two hosts (10.0.1.1 and 10.0.1.2) and their MAC addresses.
- Configured ARP poisoning targets: Target 1 → Gateway (10.0.1.1), Target 2 → Client (10.0.1.2).
- Launched MITM via **MITM → ARP Poisoning → Sniff Remote Connections**.
- Ettercap sent spoofed ARP replies to both endpoints, mapping the Attacker's MAC address to both IPs — positioning itself as a silent relay between Client and Server.

### Phase 3 — Traffic Interception
- Ran `sudo tcpdump -A tcp port http` on the Attacker VM.
- Refreshed the browser on the Client VM to generate HTTP requests.
- Successfully captured plaintext HTTP traffic including full request/response headers (e.g. `HTTP/1.1 200 OK`, `Server: Apache/2.4.41`).

### Phase 4 — Detection with Arpwatch
- Installed and configured Arpwatch on the Client VM (`sudo arpwatch -i enp0s3`).
- Re-launched the ARP poisoning attack from the Attacker VM.
- Arpwatch logged repeated **"flip flop"** entries in `/var/log/syslog`, recording the MAC address for 10.0.1.2 rapidly switching between the legitimate MAC and the attacker's MAC — a characteristic signature of ARP poisoning.

---

## Key Findings

- ARP has no authentication mechanism — devices accept unsolicited ARP replies by design.
- Once positioned as MITM, the Attacker captured all HTTP traffic in plaintext. The absence of HTTPS made full payload exposure trivial.
- Arpwatch successfully detected the attack via MAC address "flip flop" patterns, demonstrating that even basic monitoring tools provide meaningful defence against Layer-2 attacks.
- The attack is particularly effective on switched networks where traffic would otherwise be isolated.

---

## Security Takeaways

- **HTTPS is essential** — even on internal networks. HTTP traffic is fully readable under MITM conditions.
- **Dynamic ARP Inspection (DAI)** on managed switches prevents ARP spoofing at the network level.
- **Arpwatch / similar monitoring** can detect ARP poisoning in real time, though it cannot prevent it without additional network controls.
- ARP poisoning remains a relevant threat in corporate LANs, internal pentests, and red team engagements.

---

## Disclaimer

> All testing was conducted exclusively within an authorised VirtualBox academic lab environment. No real networks or third-party systems were targeted.
