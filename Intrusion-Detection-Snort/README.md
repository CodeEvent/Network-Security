# Intrusion Detection with Snort

> **Module:** COMP10014 — Network Security | University of the West of Scotland  
> **Topic:** Network IDS, Custom Rule Writing, Traffic Mirroring with iptables TEE

---

## Objective

Install, configure, and operate Snort as both a Host-based IDS (HIDS) and a Network-based IDS (NIDS) using traffic mirroring. Write custom detection rules and validate them against live generated traffic.

---

## Tools Used

| Tool | Version | Role |
|------|---------|------|
| Snort | apt (Ubuntu 20.04) | Intrusion detection engine |
| iptables | — | Traffic mirroring via TEE target |
| tcpdump / ping | — | Traffic generation and verification |
| netcat (nc) | — | UDP/TCP traffic generation |

---

## Lab Environment

```
10.0.1.0/24  →  Client VM  (10.0.1.2)
10.0.2.0/24  →  Server VM  (10.0.2.2)
10.0.3.0/24  →  Mirrored VM (10.0.3.2) ← Snort sensor
10.0.x.x     →  Router VM  (connects all subnets)
```

Snort was deployed on the **Mirrored VM** with the interface `enp0s3` configured in promiscuous mode.

---

## Methodology

### Phase 1 — Installation & Configuration
- Updated packages and installed Snort via `apt install snort`.
- Configured the Snort interface as `enp0s3` and set `HOME_NET` to `10.0.3.0/24` to match the Mirrored VM's actual subnet (verified with `ip a` and `ip route show`).
- Cleared all default rule sets in `snort.conf` to isolate custom rule behaviour.

### Phase 2 — Custom Rule Writing
Rules were written in `/etc/snort/rules/local.rules`:

```
alert icmp any any -> $HOME_NET any (msg:"ICMP detected"; sid:10001; rev:1;)
alert tcp any any -> $HOME_NET 80 (msg:"Web access detected"; sid:10002; rev:1;)
alert udp any any -> $HOME_NET any (msg:"UDP traffic detected"; sid:10003; rev:1;)
alert tcp any any -> $HOME_NET 443 (msg:"HTTPS traffic detected"; sid:10004; rev:1;)
```

Rules were validated using `sudo snort -T -i enp0s3 -c /etc/snort/snort.conf` before live deployment.

### Phase 3 — Host-Based IDS Testing
- Ran Snort in console mode: `sudo snort -A console -q -i enp0s3 -c /etc/snort/snort.conf`
- Sent ICMP packets from the Client VM to the Mirrored VM — Snort triggered `sid:10001` alerts correctly.
- Sent ICMP from Client to Router (different subnet) — Snort produced no alerts, confirming it only monitors traffic within its own subnet when operating as HIDS.
- Sent UDP to the Mirrored VM using `/dev/udp` — Snort triggered the UDP alert rule.

### Phase 4 — Network-Based IDS via Traffic Mirroring
Activated traffic mirroring on the Router VM using the iptables TEE target:

```bash
sudo iptables -t mangle -A PREROUTING -j TEE --gateway 10.0.3.2
```

This command copies all packets entering the Router — regardless of their destination — and forwards a duplicate to the Mirrored VM (10.0.3.2). Snort then detects traffic that would otherwise be invisible to it (e.g. Client → Server pings across different subnets).

After mirroring was active, Snort on the Mirrored VM successfully detected Client-to-Server ICMP traffic, demonstrating a transition from HIDS to full NIDS capability.

---

## Key Findings

- Snort as HIDS only detects traffic destined for or originating from its own interface.
- Traffic mirroring (port spanning) via `iptables TEE` transforms a HIDS deployment into a full NIDS without reconfiguring the endpoints.
- Custom rules (`sid:10001–10004`) correctly fired against all generated protocol types: ICMP, UDP, TCP.
- Snort rule syntax is straightforward but requires precise `HOME_NET` scoping to avoid missed detections.

---

## Security Takeaways

- **iptables TEE mirroring** is a practical, low-cost way to achieve network-wide visibility from a single sensor in a virtualised environment.
- **Promiscuous mode** on the NIC is a prerequisite for the sensor to receive mirrored frames.
- Real-world deployments use **dedicated span ports** on managed switches or **network taps** — the iptables TEE approach is the Linux equivalent.
- Snort rules remain one of the most portable and widely used IDS rule formats, compatible with Suricata and many SIEM platforms.

---

## Disclaimer

> All testing was conducted exclusively within an authorised VirtualBox academic lab environment. No real networks or third-party systems were targeted.
