# Features

Checklist of product goals delivered since the start of the project.

## Core

- [x] Dual personality → **4 smart spit modes** (uncensored / malware / antipub / secure)
- [x] **Local-first**: hosts → Unbound local-data/cache → DoT → root
- [x] Unbound **mounted `unbound.conf`** (DoT forward include active) + `local-zone: static` + serve-expired + cache volume
- [x] Déploiements : **Pi** · **VM Freebox (option)** · **Windows natif** (`dnsproxy.exe`, sans Docker)
- [x] Promesse produit : **DNS1 = IP du résolveur** → ça résout (DNS2 SOS optionnel)
- [x] **LAN only** — pas d’exposition Internet (`assert-lan-only.py`, bind `HOST_IP`)
- [x] Max **uncensoring** DoT catalogue + plain SOS reachable on Free ISP
- [x] **Pi-hole-like** gravity via Blocky (+ uBlock DNS + anti–anti-adblock)
- [x] DoH / DoT / DoQ (libre) · DoH / DoT (Blocky modes)
- [x] DNSCrypt proxy (→ Quad9 nofilter, dernier recours — Quad9 retiré de France 2026-11-24) + optional LAN DNSCrypt server
- [x] Freebox OS **VM ARM64** QCOW2 + cloud-init all-in-one
- [x] Safe DHCP: SOS `185.222.222.222` (dns.sb) + DNS2 = VM (never PC as LAN resolver)
- [x] Anti–DNS menteur (OONI-like) + web-connectivity lite
- [x] Credits + **GitHub Pages** illustrated guides
- [x] Wi‑Fi / LAN operator guide
- [x] Client profiles (Firefox / Apple / Android / Windows DoH)
- [x] CI validate + list health + anti-lie probe + Pages deploy
- [x] Automated CI: regen PRs, release tags, Dependabot, docs-ci, weekly qcow2
- [x] Anti-degradation watchdog (SOS/DoT/lists/Pages/invariants → issue)
- [x] Link-health + stale automation
- [x] Quad9 ops check (SOS `.10` déclassé, `isitblocked`, DoH HTTP/2 — diagnostic non bloquant depuis la France)

## Pi-hole-like (Blocky)

- [x] Multi-list gravity + 12h refresh
- [x] Whitelist / extra blacklists (files)
- [x] Groups pihole / ublock / anti_adblock / malware
- [x] NXDOMAIN blocking
- [x] Admin UI on secure `:3080`
- [x] Manual list refresh script
- [x] CSV query log (7 days) on secure — local VM disk only
- [ ] Pi-hole DHCP / teleporter / regex UI — **out of scope**
- [ ] Cloud analytics — **out of scope** (privacy)
## Operator docs

- [x] README (VM canon)
- [x] CHANGELOG / CONTRIBUTING / SECURITY
- [x] docs/pihole-parity.md · filtering · resilience · wifi-lan
- [x] GitHub Pages site/

See [CHANGELOG.md](CHANGELOG.md) for release notes.
