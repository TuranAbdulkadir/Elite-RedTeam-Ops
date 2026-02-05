# Project Voldemort - EDR Evasion Framework 🦇

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Platform-Windows-0078d6?style=for-the-badge&logo=windows"/>
  <img src="https://img.shields.io/badge/Level-Advanced-red?style=for-the-badge"/>
</p>

## ⚠️ LEGAL DISCLAIMER

**FOR EDUCATIONAL AND AUTHORIZED TESTING ONLY**

These techniques are used by real-world malware. Understanding them is essential for:
- Red Team operators simulating APT attacks
- Blue Team defenders building detection rules
- Malware analysts understanding evasion tactics

Unauthorized use is illegal and unethical.

---

## 🦹 Overview

**Project Voldemort** demonstrates advanced EDR (Endpoint Detection & Response) evasion techniques. Modern EDRs hook Windows APIs to monitor process behavior. This framework shows how attackers bypass these hooks.

## 🔥 Modules

### 1. Hell's Gate (`hells_gate.py`)
**Direct Syscall Invocation**

Instead of calling hooked `ntdll.dll` functions:
```
Normal: Your Code -> ntdll.dll (HOOKED) -> Kernel
Bypass: Your Code -> Direct Syscall Assembly -> Kernel
```

Features:
- Dynamic syscall number resolution
- Generates shellcode stubs for any NT function
- Detects hooked functions automatically

### 2. API Unhooking (`unhooking.py`)
**In-Memory Hook Removal**

Reads clean `ntdll.dll` from disk and overwrites the hooked `.text` section in memory.

```
Before: ntdll!NtAllocateVirtualMemory -> JMP <EDR_HOOK>
After:  ntdll!NtAllocateVirtualMemory -> mov r10, rcx; mov eax, 0x18; syscall
```

### 3. PPID Spoofing (`ppid_spoof.py`)
**Parent Process ID Manipulation**

Makes malicious processes appear to be children of legitimate system processes.

```
Suspicious: python.exe (PID: 1234) -> cmd.exe (PID: 5678)
Spoofed:    explorer.exe (PID: 100) -> cmd.exe (PID: 5678)
```

### 4. Process Injection (`injection.py`)
**Remote Code Execution Techniques**

| Technique | Stealth | Description |
|-----------|---------|-------------|
| Classic Remote Thread | Low | CreateRemoteThread |
| APC Injection | Medium | Queue to existing thread |
| Early Bird | High | APC before process init |
| Process Hollowing | High | Replace process memory |

## 📁 Project Structure

```
Voldemort-Evasion/
├── hells_gate.py      # Direct syscall generation
├── unhooking.py       # EDR hook removal
├── ppid_spoof.py      # Parent PID manipulation
├── injection.py       # Process injection techniques
└── README.md          # This file
```

## 🧪 Usage (Lab Environment Only!)

```bash
# Run Hell's Gate to generate syscall stubs
python hells_gate.py

# Check for and remove EDR hooks
python unhooking.py

# Demonstrate PPID spoofing
python ppid_spoof.py

# Show injection techniques
python injection.py
```

## 📚 Technical Background

### Why EDRs Hook ntdll.dll
- `ntdll.dll` is the gateway to the Windows kernel
- Every user-mode Windows API eventually calls an `Nt*` function
- By hooking these, EDRs see everything a process does

### Syscall Numbers
Windows syscall numbers change between versions:
- Windows 10 1809: `NtAllocateVirtualMemory` = 0x18
- Windows 10 20H2: Different!
- Windows 11: Different again!

Hell's Gate dynamically reads these from memory.

### Detection Opportunities (For Defenders)
- Syscall instruction from non-ntdll memory
- ntdll.dll memory vs disk mismatch
- PPID/PID relationship anomalies
- Thread start address not in module

## 🎓 Learning Resources

- [Hell's Gate Original Paper](https://vxug.fakedomain.com/papers/VXUG/Exclusive/HellsGate.pdf)
- [Cobalt Strike Malleable C2](https://cobaltstrike.com/help-malleable-c2)
- [MITRE ATT&CK - Defense Evasion](https://attack.mitre.org/tactics/TA0005/)

---

**Author:** Security Research Portfolio  
**Purpose:** Red Team Training & EDR Evasion Research
