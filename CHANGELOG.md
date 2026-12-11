# Changelog

All notable changes to **freebox-dns** are documented here.  
Format inspired by [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added

- **Uncensored refresh (2026-12-11)** — new verified DoT/DoH upstreams from the [Rawsec article](https://blog.raw.pm/en/adopt-free-uncensored-dns-server/) (2026-11-29) + X thread: **dns.sb** (`dot.sb`, SOS #1), **FDN** (`ns0/ns1.fdn.fr`, DoT/DoH only), **DNSForge Blank** (`blank.dnsforge.de`), **ledns.eu**, **bortzmeyer.fr** (`dot.bortzmeyer.fr`), **Aquilenet** (`dns.aquilenet.fr`), **La Contre-Voie** (`doh.lacontrevoie.fr`, DoH only), **dns.watch** (plain :53 only) — all endpoints verified against official sources, see [docs/upstreams-uncensoring.md](docs/upstreams-uncensoring.md)
- Catalog `retirements_2026`: Cloudflare `1.1.1.1` withdrawal from Belgium effective **2027-01-02** (Brussels Commercial Court, DAZN / The 12th Player, €100k/day; northern France users may also be cut off) — [docs/public-dns-landscape.md](docs/public-dns-landscape.md)
- Docs: sibling project [dns-souverain](https://github.com/Patart50/dns-souverain) credited; BIND9 mentioned as an alternative local engine (project stays on Unbound); decentralised DNS noted as a future track

### Changed

- **SOS / FREEBOX_DNS pins remapped**: DNS1 = `185.222.222.222` (dns.sb), DNS2 = `94.140.14.140` (AdGuard NF), DNS3 = `45.11.45.11` (dns.sb alt); Quad9 `9.9.9.10` is now **last resort only** (withdrawn from France 2026-11-24)
- Unbound forwards, dns-libre bootstrap/fallback, Blocky bootstrap, client profiles, DHCP JSON, `.env.example`, dnscrypt-proxy bootstrap, Windows dnsproxy template, anti-lie probe control resolvers, safe-deploy script and CI workflows updated to the new SOS order (Quad9 last, Mullvad gone)
- Anti-degradation invariants now read live pins from the catalog instead of the historical snapshot

### Removed

- **Mullvad public DNS** (`dns.mullvad.net` / `194.242.2.2`) — service shut down 2026-11-02; removed from all active configs, including Unbound static `a-records` (which pinned answers to the dead IP)
- **Quad9 as primary** (`9.9.9.10` / `dns10.quad9.net`) — withdrawn from France 2026-11-24 (Paris court, beIN request); kept as last resort only, outside France; DNSCrypt Quad9 stamps kept (no other provider stamp can be invented)
- Not integrated (endpoints not verifiable on an official source, 2026-12-11): ShaftInc.fr, OpenNIC DE DoT hostnames, chenu.ch — documented in [docs/upstreams-uncensoring.md](docs/upstreams-uncensoring.md)

### Fixed

- CI: Blocky YAML CRLF drift on Linux runners (`.gitattributes` eol=lf)
- CI: lychee v0.24 — `--include-mail=false` (was `--exclude-mail`)
- CI: static job `permissions` (dynamic `&&`/`||` expressions rejected by Actions)
- CI: strip accidental UTF-8 BOM; valid ULA IPv6 example (`fd00:fb0d::/64`)
- CI: Quad9 DoH check accepts HTTP/2 even when JSON GET returns 400
- Unbound: include local-data **before** `forward-zone:`; move serve-expired into `unbound.conf` `server:` (fixes smoke syntax error)

## [1.3.0] — 2026-09-20

### Added

- **Windows natif** (`scripts/windows-native/`) : `dnsproxy.exe` sans Docker — [docs/deploy-windows.md](docs/deploy-windows.md)
- Hub déploiement multi-cible [docs/deploy.md](docs/deploy.md) (Pi / VM / Windows)
- **LAN-only** : refuse bind public / `0.0.0.0` — [docs/lan-only.md](docs/lan-only.md) · `scripts/assert-lan-only.py`
- Shared CI gates: `ci-conf-lint.py` + reusable workflow; `changelog-check`, `labeler`, `docs-lint` (lychee)
- Hardened workflows: scoped write perms, qcow2 no mid-build cancel, link-health fail-closed criticals, Pages deploy timeout
- **Unbound resilience (full chain)**: custom mounted `unbound.conf` with **active** DoT
  `forward-records.conf` include; `local-zone: … static` for critical + anti-lie names;
  `serve-expired: yes` + `serve-expired-client-timeout: 0` in `a-records.conf`;
  `a-records.critical.conf` + `srv-records.conf` mounts; `scripts/verify-unbound-forwards.sh`;
  `blocky-custom-dns.yml` stub (hostsFile only); acceptance tests in `docs/resilience.md`

### Changed

- README / docs / site : parité Pi-hole **honnête** (Blocky, UI secure only, hors scope)
- Product DHCP : **DNS1 = HOST_IP**, **DNS2 = 9.9.9.10** (SOS)
- PR template + CONTRIBUTING (LAN-only, regen clients, pas de FTL)
- « smart spit » = marque volontaire (4 personnalités par port/DoH)
- Multi-host framing (Pi / Freebox VM / Windows) — Freebox optional

### Documentation

- GitHub Pages Wi‑Fi / LAN guide; deploy hub; lan-only; pihole-parity
- CI docs (`docs/ci.md`) — reusable conf-lint, changelog-check, labeler, docs-lint
- Quad9 matrix, public DNS landscape, CaptainDNS ops

### CI / Automation

- Harden all workflows: `permissions`, `concurrency`, timeouts, path filters
- Blocky generator **drift gate**; smoke artifacts on failure
- Anti-lie + blocklist stamp open **PRs** (no silent `git push || true`)
- Pages PR link-check + post-deploy curl verify
- Weekly qcow2 schedule + cloud image cache; kit on every packaging PR
- Nightly `ci-regen` (Blocky + client profiles → PR)
- `release.yml` from `v*.*.*` tags + CHANGELOG notes
- Dependabot for GitHub Actions
- `docs-ci.yml` / `docs-lint.yml` / `changelog-check.yml` / `labeler.yml`
- **Anti-degradation watchdog** → GitHub issue
- **Link-health** daily + **stale** bot

## [1.2.0] — 2026-09-20

### Added

- **Smart spit modes**: `uncensored` · `malware` · `antipub` · `secure`
- Unbound **local-first**: `a-records.critical.conf`, serve-expired cache volume, warm scripts
- Wi‑Fi / LAN docs — resolver = Freebox VM, not Windows PC
- Client profiles regenerated for VM `HOST_IP`
- `scripts/set-windows-wifi-dns-to-vm.ps1`
- Pi-hole-like **CSV query log** (7 days) on `dns-secure`
- `scripts/blocky-refresh-lists.sh` (gravity refresh)
- CHANGELOG, CONTRIBUTING, SECURITY, FEATURES, issue templates, `docs/pihole-parity.md`

### Changed

- DHCP SOS plain UDP → Quad9 `9.9.9.10` / Mullvad / AdGuard (UncensoredDNS/DG = DoT only on Free ISP)
- README / Pages: production = Freebox OS VM

### Fixed

- Malware mode port `5355` → `5357` (LLMNR conflict)
- Freebox DHCP API 403 when app lacks `settings`
- warm-unbound-runtime.sh CRLF / `.env` BOM on Debian

## [1.1.0] — 2026-09-19

### Added

- Full **CREDITS** + illustrated **GitHub Pages** (`site/`)
- Freebox OS **QCOW2 ARM64** all-in-one + cloud-init + deploy helper
- OONI-like **anti–DNS menteur** + web-connectivity lite
- Max uncensoring DoT catalogue
- Safe Freebox deploy (SOS before DHCP)
- DoH / DoT / DoQ on dns-libre; DoH/DoT on Blocky modes
- Pi-hole / uBlock / anti–anti-adblock lists via Blocky groups

### Changed

- Dual stack → four personalities sharing Unbound

## [1.0.0] — 2026-09-18

### Added

- Initial dual DNS: **dns-libre** (uncensoring) + **dns-secure** (Blocky)
- Pinned Freebox DNS identities (`FREEBOX_DNS_1..5`)
- Docker Compose local-only binds, CI validate/health
- Lexicon mapping Freebox pins → local personalities

[Unreleased]: https://github.com/dlnraja/freebox-dns/compare/main...HEAD
[1.2.0]: https://github.com/dlnraja/freebox-dns/commits/main
