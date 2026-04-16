<div align="center">
  <img src="https://raw.githubusercontent.com/m4rvxpn/portex/main/PORTEX.png" width="300"/>
</div>

**PORTEX** is an AI-native, firewall-evasive port scanner written in Go. It replicates nmap's complete scanning architecture — all 13 scan types, service detection, OS fingerprinting, and NSE-equivalent Lua scripting — while adding five AI layers that make every scan adaptive, evasive, and enriched.

## Quick Navigation

| Page | Description |
|---|---|
| [[Installation]] | Prerequisites, build, Docker, setcap, LLM setup |
| [[Architecture]] | Internals, concurrency model, AI pipeline, package graph |
| [[Scan-Modes]] | Every mode explained with packet-level detail |
| [[AI-Layers]] | RL agent, mutator, protocol obfuscation, mimicry, LLM enrichment |
| [[Output-Formats]] | JSON, BBOT NDJSON, nmap XML, CSV, nuclei YAML |
| [[REST-API]] | Endpoint reference, auth, SSE streaming |
| [[bbot-Integration]] | Phantom-easm pipeline wiring, proxy, dedup |
| [[Configuration]] | All flags, env vars, config file format |
| [[Use-Cases]] | Red team, bug bounty, asset inventory, EASM, CI/CD |
| [[Firewall-Lab]] | Docker lab for testing all 5 AI layers against live AI firewalls |

## Five AI Layers

```
Probe dispatch
    │
    ├─ Layer 1: RL Probe Optimizer   → selects flags, TTL, source port per target state
    ├─ Layer 2: Payload Mutator      → fragments, pads, urgent pointer, source routing
    ├─ Layer 3: Protocol Obfuscation → QUIC, DNS-tunnel, IPv6 ext-hdr, ICMP covert
    ├─ Layer 4: Traffic Mimicry      → per-OS window sizes, TTL spoofing, decoy flood
    │
    └─ Raw socket → target
           │
           └─ Layer 5: LLM Enrichment → CVE lookup, nuclei template gen, vuln summary
```

## Quick Start

```bash
# Install libpcap
sudo apt-get install -y libpcap-dev

# Build
git clone https://github.com/m4rvxpn/portex
cd portex && make build

# First scan
sudo ./bin/portex scan -t 192.168.1.1 -p top1000 --mode syn

# Full stealth scan with all AI layers
sudo ./bin/portex scan -t 192.168.1.1 -p top1000 --mode stealth \
  --rl --mutate --mimic --llm --output bbot,json,nuclei-yaml
```

## Scan Modes at a Glance

| Flag | Description |
|---|---|
| `--mode syn` | SYN stealth — half-open, fastest, least logged |
| `--mode connect` | TCP connect — no raw socket needed |
| `--mode ack` | ACK probe — firewall rule mapping |
| `--mode fin` | FIN — evades stateless filters |
| `--mode xmas` | FIN+PSH+URG |
| `--mode null` | No TCP flags |
| `--mode window` | Window size side-channel |
| `--mode maimon` | FIN+ACK BSD variant |
| `--mode udp` | UDP with ICMP correlation |
| `--mode sctp` | SCTP INIT |
| `--mode ipproto` | Supported IP protocols |
| `--mode idle` | Blind scan via zombie host |
| `--mode stealth` | RL-selected mode per port/RTT |

## Legal

Portex is for authorized security testing only. Use against systems you own or have explicit written permission to test.
