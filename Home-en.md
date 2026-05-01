# NetMedic English Wiki

> Language: [简体中文](Home-zh-CN) | English

NetMedic is a cross-platform DNS and network connectivity doctor. Windows has the full repair backend today, especially for machines behind soft routers, policy routers, VPN exits, regional split-routing setups, or networks where UDP/53 DNS is intercepted. macOS and Linux support is available as a pure-Python package/runtime preview while their DNS-mutating backends land.

Current package version: `1.0.1b1` / `1.0.1 preview beta1`  
License: MIT  
Repository: [Birditch/NetMedic](https://github.com/Birditch/NetMedic)

## What NetMedic Solves

NetMedic is built for cases where the network mostly works but DNS behavior is wrong enough to cause hard-to-explain failures:

- Overseas websites occasionally stall, then work after a refresh.
- Single sign-on or region-sensitive services see the wrong region.
- Domestic services resolve to foreign edge IPs and become slow or risky.
- Changing Windows DNS appears to do nothing because UDP/53 is intercepted.
- You want Windows 11 native DoH, but need to know which provider is fast and clean for your route.

NetMedic first measures the failure mode, then offers a reversible repair path.

## Core Capabilities

| Capability | Description |
|---|---|
| Interactive launcher | First-run language and country/region wizard, then a Rich-rendered numbered menu |
| Dependency bootstrap | Prompts to install missing Python dependencies and restarts the launcher |
| Network checkup | Active adapter, domestic/international connectivity, MTU, DNS speed, pollution checks |
| DNS pollution detection | Uses known poison IPs and suspicious latency signals |
| Real DoH benchmark | Tests DNS-over-HTTPS over HTTPS:443, outside UDP/53 interception |
| Top 5 picker | Lets the user select from the fastest clean DoH providers |
| NRPT split DNS | Routes region-sensitive namespaces to region-appropriate DNS |
| IPv6-aware setup | Registers IPv6 DoH IPs only when IPv6 is actually reachable and accepted |
| Backup and restore | Takes a DNS snapshot before changes; `restore` rolls back |
| Hosts repair | Detects duplicate, blackhole, and malformed entries without touching other tools' marker blocks |
| Multilingual UI | Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Russian |

## Platform Status

| Platform | Status |
|---|---|
| Windows 10 / 11 | Full diagnostic and repair support; Windows 11 is recommended for native system DoH setup |
| macOS 12+ | Pure-Python package/runtime preview; DNS-mutating backend in progress |
| Linux | Pure-Python package/runtime preview; resolver backend in progress |

The cross-platform abstraction is scaffolded in `netmedic/platform_adapter.py`. See [[Roadmap|Roadmap-en]] for planned macOS and Linux work.

## Recommended Reading Order

1. [[Getting Started|Getting-Started-en]]
2. [[Installation|Installation-en]]
3. [[Commands|Commands-en]]
4. [[DNS and DoH Concepts|DNS-and-DoH-Concepts-en]]
5. [[Troubleshooting|Troubleshooting-en]]
6. [[Configuration and State|Configuration-and-State-en]]
7. [[Contributing|Contributing-en]]
8. [[Roadmap|Roadmap-en]]
9. [[FAQ|FAQ-en]]

## Fastest Path

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
python run.py
```

Running without arguments opens the interactive launcher. Read-only diagnostics do not require administrator privileges. Commands that write system DNS, NRPT, hosts, or restore state require an elevated PowerShell.

## Safety Model

NetMedic backs up DNS state before mutating it. To roll back:

```powershell
python run.py restore
```

NetMedic does not silently upload telemetry. Any future speed/pollution submission feature should remain explicit opt-in.
