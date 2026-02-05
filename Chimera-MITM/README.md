# Project Chimera - Network Adversary Platform 🕸️

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Scapy-2.4+-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Attack-MITM-red?style=for-the-badge"/>
</p>

## ⚠️ LEGAL DISCLAIMER

**FOR EDUCATIONAL AND AUTHORIZED PENETRATION TESTING ONLY**

Man-in-the-Middle attacks are illegal without explicit authorization. Only use these tools:
- On networks you own
- In lab environments
- With written permission from network owners

---

## 🕷️ Overview

**Project Chimera** is a comprehensive Man-in-the-Middle (MITM) framework demonstrating network-layer attacks. It intercepts, analyzes, and manipulates network traffic between victims and their destinations.

## 🔥 Attack Modules

### 1. ARP Spoofing (`arp_spoof.py`)
**Redirect network traffic through your machine**

```
Before:  Victim ──────────────> Gateway ──> Internet
After:   Victim ──> Attacker ──> Gateway ──> Internet
```

Features:
- Automatic MAC address resolution
- Bidirectional poisoning (victim ↔ gateway)
- Automatic ARP table restoration on exit
- IP forwarding management

### 2. Packet Sniffer (`sniffer.py`)
**Capture and analyze network traffic**

Capabilities:
- HTTP request/response logging
- Credential extraction from POST data
- DNS query monitoring
- Cookie capture

### 3. DNS Spoofing (`dns_spoof.py`)
**Redirect DNS queries to fake servers**

```
Victim: "What's the IP of bank.com?"
Real:   "It's 1.2.3.4"
Spoofed: "It's 192.168.1.100" (our phishing page)
```

### 4. SSL Stripping (`ssl_strip.py`)
**Downgrade HTTPS to HTTP**

- Intercepts HTTPS redirects
- Replaces `https://` with `http://`
- Removes HSTS headers
- Relays traffic to real servers

## 📁 Project Structure

```
Chimera-MITM/
├── arp_spoof.py     # ARP cache poisoning
├── sniffer.py       # Packet capture & analysis
├── dns_spoof.py     # DNS redirection
├── ssl_strip.py     # HTTPS downgrade attack
└── README.md        # This file
```

## 🔧 Requirements

```bash
pip install scapy
# Linux only for netfilterqueue:
pip install NetfilterQueue
```

**Note:** Requires root/admin privileges for raw socket access.

## 🚀 Usage

### Full MITM Attack Chain

```bash
# Terminal 1: Start ARP Spoofing
sudo python arp_spoof.py -t 192.168.1.100 -g 192.168.1.1

# Terminal 2: Start Packet Sniffer
sudo python sniffer.py -i eth0 -f "tcp port 80"

# Terminal 3: (Optional) DNS Spoofing
sudo python dns_spoof.py -d target.com -i 192.168.1.50
```

### Individual Demos

```bash
# See how each attack works (no actual attack)
python arp_spoof.py --demo
python sniffer.py --demo
python dns_spoof.py --demo
python ssl_strip.py --demo
```

## 📚 Attack Theory

### Why ARP Spoofing Works

ARP (Address Resolution Protocol) maps IP addresses to MAC addresses. It's a **trust-based protocol** with no authentication:

1. Attacker sends: "192.168.1.1 is at AA:BB:CC:DD:EE:FF"
2. Victim trusts this and updates ARP cache
3. All traffic to 192.168.1.1 now goes to attacker

### Combining Attacks

The power of Chimera is combining modules:

```
ARP Spoof → Traffic flows through attacker
    ↓
Sniffer → Capture all HTTP traffic
    ↓
DNS Spoof → Redirect specific domains
    ↓
SSL Strip → Downgrade HTTPS to capture credentials
```

## 🛡️ Defense Mechanisms

As a security professional, know how to defend:

| Attack | Defense |
|--------|---------|
| ARP Spoofing | Static ARP entries, Dynamic ARP Inspection (DAI) |
| DNS Spoofing | DNSSEC, DNS over HTTPS (DoH) |
| SSL Stripping | HSTS, HSTS Preload List, Certificate Pinning |
| Packet Sniffing | Encryption (TLS), VPN |

## 🎓 Learning Path

1. Understand ARP protocol (Wireshark labs)
2. Learn TCP/IP fundamentals
3. Study TLS/SSL handshake
4. Practice in isolated lab (VirtualBox)

---

**Author:** Security Research Portfolio  
**Purpose:** Red Team Training & Network Security Research
