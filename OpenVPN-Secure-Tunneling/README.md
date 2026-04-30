# OpenVPN Secure Tunnelling

> **Module:** COMP10014 — Network Security | University of the West of Scotland  
> **Topic:** VPN Configuration, Public Key Infrastructure, Certificate Management

---

## Objective

Build a fully functional OpenVPN deployment from scratch — including PKI setup, certificate authority creation, server and client certificate signing, and encrypted tunnel establishment across multiple scenarios.

---

## Tools Used

| Tool | Version | Role |
|------|---------|------|
| OpenVPN | 2.4.12 | VPN client/server |
| EasyRSA | apt (Ubuntu 20.04) | PKI and certificate management |
| OpenSSH | — | Secure certificate transfer between VMs |
| OpenSSL | — | Underlying cryptographic library |

---

## Lab Environment

```
[Server VM]  10.0.2.2  — OpenVPN server, CA, PKI authority
[Client VM]  10.0.1.2  — OpenVPN client
[Router VM]             — Inter-subnet routing
```

---

## Methodology

### Phase 1 — PKI Initialisation (Server VM)

Built a complete Public Key Infrastructure using EasyRSA:

1. Installed EasyRSA and initialised a new PKI directory: `./easyrsa init-pki`
2. Created the Certificate Authority: `./easyrsa build-ca`  
   — Generated CA private key and self-signed CA certificate stored in `/etc/openvpn/easy-rsa/pki/`
3. Generated server certificate and key: `./easyrsa build-server-full server`
4. Generated client certificate and key: `./easyrsa build-client-full client`
5. Generated an additional client identity for scenario testing: `./easyrsa build-client-full attacker`
6. Generated Diffie-Hellman parameters: `./easyrsa gen-dh`  
   — DH parameters enable secure ephemeral key exchange during session establishment

All certificates were signed by the same CA, establishing a chain of trust between all parties.

### Phase 2 — Certificate Distribution

Installed OpenSSH on both VMs and used `scp` to securely transfer client credentials from the Server VM to the Client VM:

```bash
scp osboxes@10.0.2.2:/etc/openvpn/easy-rsa/pki/ca.crt ~/vpn-certs/
scp osboxes@10.0.2.2:/etc/openvpn/easy-rsa/pki/issued/client.crt ~/vpn-certs/
scp osboxes@10.0.2.2:/etc/openvpn/easy-rsa/pki/private/client.key ~/vpn-certs/
```

Files required on the Client VM: `ca.crt`, `client.crt`, `client.key`

### Phase 3 — VPN Configuration & Tunnel Establishment

Created OpenVPN configuration files for both server and client, specifying:
- Certificate and key paths
- Cipher and TLS settings
- Tunnel interface (`tun`) and IP addressing
- Protocol (UDP) and port

Established encrypted tunnel and verified end-to-end connectivity across the VPN.

---

## PKI Structure

```
Certificate Authority (CA)
├── ca.crt          — Root certificate (trusted by all parties)
├── ca.key          — CA private key (kept on server only)
├── server.crt      — Server certificate (signed by CA)
├── server.key      — Server private key
├── client.crt      — Client certificate (signed by CA)
├── client.key      — Client private key
├── attacker.crt    — Second client certificate
└── dh.pem          — Diffie-Hellman parameters
```

---

## Key Concepts Demonstrated

| Concept | Implementation |
|---------|---------------|
| **PKI trust model** | All certs signed by single CA — mutual verification |
| **Diffie-Hellman key exchange** | Ephemeral shared secret — forward secrecy |
| **Certificate-based auth** | No passwords — identity proven via signed certificates |
| **Secure credential transfer** | `scp` over SSH — no plaintext transmission of keys |
| **TUN interface** | Layer-3 virtual network adapter for routed VPN |

---

## Security Takeaways

- Certificate-based authentication is significantly stronger than password-based VPN auth — a compromised password doesn't grant access without the corresponding private key.
- The CA's private key (`ca.key`) must be protected — anyone who obtains it can sign fraudulent certificates trusted by all VPN participants.
- Diffie-Hellman parameters ensure **forward secrecy** — past sessions remain secure even if long-term keys are later compromised.
- OpenVPN over UDP is preferred for performance; TCP is used when UDP is blocked by firewalls.

---

## Disclaimer

> All testing was conducted exclusively within an authorised VirtualBox academic lab environment. No real networks or third-party systems were targeted.
