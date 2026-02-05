# Project Titan - APT-Grade C2 Framework 🎯

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/License-Educational-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge"/>
</p>

## ⚠️ DISCLAIMER

**This project is for EDUCATIONAL and AUTHORIZED SECURITY TESTING purposes ONLY.**

Unauthorized access to computer systems is illegal. The author is not responsible for any misuse. Only use in controlled lab environments with explicit permission.

---

## 🎯 Overview

**Project Titan** is an Advanced Persistent Threat (APT) simulation framework demonstrating professional-grade Command & Control (C2) infrastructure. Unlike basic reverse shells, Titan implements the same techniques used by nation-state threat actors.

## 🔥 Key Features

### 🌐 DNS Tunneling
- All C2 traffic passes through DNS queries (TXT records)
- Bypasses firewalls that only allow DNS (port 53)
- Extremely difficult to detect with standard network monitoring

### 🔐 End-to-End Encryption
- AES-256 encryption (Fernet) for all command/response data
- Encryption keys are never transmitted in plaintext
- Perfect Forward Secrecy capable

### 🦎 Malleable C2 Profiles
- Traffic morphing to mimic legitimate services:
  - **Amazon** - Looks like shopping/AWS API calls
  - **Google** - Mimics search autocomplete
  - **Microsoft** - Simulates Office 365 API traffic

### 🎭 Anti-Analysis
- **Jitter/Sleep Randomization**: Evades traffic pattern analysis
- **Anti-Sandbox Detection**: Checks for VM artifacts, low RAM, few processes
- **In-Memory Execution Ready**: Architecture supports reflective loading

## 📁 Project Structure

```
Titan-C2/
├── server.py              # Team Server (Operator Console)
├── agent.py               # Implant/Beacon (Target Machine)
├── malleable_profiles.py  # Traffic Masking Profiles
├── requirements.txt       # Python Dependencies
└── README.md              # This file
```

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install dnslib cryptography dnspython psutil
```

### 2. Start the Team Server
```bash
python server.py
```

### 3. Deploy the Agent (In Lab Only!)
```bash
# On target machine (YOUR OWN LAB MACHINE)
python agent.py
```

### 4. Interact with Agents
```
Titan> list                    # List connected agents
Titan> task <agent_id> whoami  # Execute command
Titan> results <agent_id>      # View command output
```

## 🧪 How DNS Tunneling Works

```
┌─────────────┐                    ┌─────────────┐
│   Agent     │  DNS Query (TXT)   │  C2 Server  │
│  (Target)   │ ──────────────────>│  (Attacker) │
│             │                    │             │
│             │  DNS Response      │             │
│             │ <──────────────────│             │
└─────────────┘                    └─────────────┘

Query:  beacon.ABC123.titan.local → "Any tasks?"
Response: TXT "TASK:encrypted_command..." 
```

## 📚 Technical Deep Dive

### Why DNS?
- DNS is allowed through almost every firewall
- Often not inspected/logged as thoroughly as HTTP
- Looks like normal DNS resolution

### Encryption Flow
1. Server generates Fernet key at startup
2. Key is embedded in agent before deployment
3. All tasks/results are encrypted client-side/server-side
4. Even if DNS traffic is captured, payload is encrypted

## 🔬 Detection & Defense

As a security professional, understand that this can be detected by:
- **DNS Query Volume Analysis**: Unusual TXT record queries
- **Domain Reputation**: Unknown domains with high query rates
- **Payload Size**: DNS responses larger than typical
- **Behavioral Analysis**: Periodic DNS queries from same host

## 📜 Legal Notice

This tool is provided for security research and education. Usage against systems without authorization is:
- **Illegal** under CFAA (USA), Computer Misuse Act (UK), and similar laws globally
- **Unethical** and against professional security standards

Always obtain written permission before testing.

---

**Author:** Security Research Portfolio  
**Purpose:** Red Team Training & Education
