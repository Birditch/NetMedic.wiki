# Roadmap

> Language: [简体中文](Roadmap) | English

This is the wiki summary of planned work tracked in `ROADMAP.md`.

## Cross-Platform Support

Windows is the main runtime today. The platform abstraction is already scaffolded.

### macOS Backend

Planned:

- Active interface discovery via `scutil --dns` and `networksetup -listallnetworkservices`.
- DNS apply/reset via `networksetup -setdnsservers`.
- DNS flush via `dscacheutil -flushcache` and `killall -HUP mDNSResponder`.
- Hosts repair for `/etc/hosts`.
- Split DNS via `/etc/resolver/<domain>` files because macOS has no NRPT equivalent.

### Linux Backend

Planned:

- Detect resolver stack: systemd-resolved, NetworkManager, or plain `/etc/resolv.conf`.
- Apply DNS via `resolvectl` or `nmcli`.
- Flush DNS through `resolvectl flush-caches` or service restart.
- Hosts repair for `/etc/hosts`.
- Split DNS through systemd-resolved per-link DNS.

## Richer Network Snapshot

Planned `network_snapshot()` support:

- All adapters, not only the default-route adapter.
- MAC address and link speed.
- DHCP server and lease timing.
- DNS suffixes and NetBIOS over TCP/IP state.
- IPv6 prefixes, temporary addresses, and scope IDs.
- Routing table summary.
- VPN tunnel detection.

The output will likely appear through `status --verbose` or an equivalent menu action.

## DNS Scope and IPv6

Done:

- Three scope levels: `country`, `country+majors`, `all`.
- Prompt or setting for IPv6 DoH registration only when IPv6 works.

Planned:

- Suggest a regional preset based on exit ASN.
- Support custom providers in `~/.netmedic/providers.json`.

## Localization

Done:

- Menu, label, wizard, and scope keys in English and Simplified Chinese.

Planned:

- Complete new scope and IPv6 strings for Traditional Chinese, Japanese, Korean, and Russian.
- Translate provider notes.
- Add locale stubs for `pt-BR`, `de`, `fr`, `es`, and `vi`.

## Diagnostic Depth

Planned:

- DNSSEC validation checks.
- ECS opt-out detection.
- DoT support.
- Local DoH proxy mode.

## Telemetry Policy

NetMedic does not call home by default.

If anonymous speed/pollution submissions are added later, they should remain explicit opt-in and require confirmation before every submission.
