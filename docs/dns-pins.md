# Identité des 5 DNS épinglés (FREEBOX_DNS_1..5)

Pins **plain UDP** pour DHCP SOS / bootstrap (joignables en clair ; ordre révisé le 2026-12-11 — voir [upstreams-uncensoring.md](upstreams-uncensoring.md)).
UncensoredDNS + Digitale Gesellschaft restent dans le **catalogue DoT** (UDP/53 souvent filtré).

> **Historique des pins :** avant le 2026-12-11, FREEBOX_DNS_1 = Quad9 `9.9.9.10` et FREEBOX_DNS_2 = Mullvad `194.242.2.2`. Mullvad DNS public est mort le 2026-11-02 ; Quad9 a retiré son service de France le 2026-11-24 (décision du tribunal judiciaire de Paris, demande beIN). Le snapshot `config/freebox-dns-snapshot.json` (capture 2026-09-20) conserve les anciens pins à titre historique — ne pas l'utiliser pour épingler un nouveau déploiement.

| Pin | IP | Nom | Lexique | Rôle |
| --- | --- | --- | --- | --- |
| FREEBOX_DNS_1 | `185.222.222.222` | **dns.sb** | no filtering (sauf obligations légales), no log, no ECS, DNSSEC, anycast | DHCP SOS #1 + bootstrap rapide |
| FREEBOX_DNS_2 | `94.140.14.140` | **AdGuard Non-filtering** | non-filtering (≠ dns.adguard.com) | DHCP SOS #2 |
| FREEBOX_DNS_3 | `45.11.45.11` | **dns.sb (alt)** | même service que #1, seconde IP | DHCP SOS #3 |
| FREEBOX_DNS_4 | `45.90.28.0` | **NextDNS** | firewall DNS, denylist, profiles | Donneur du bit `threat-local` — **pas** amont primaire |
| FREEBOX_DNS_5 | `192.168.1.254` | **Passerelle Freebox** | gateway, LAN, last hop | Bit `lan-gateway` — bind local-only + repli ultime |

**Dernier recours (hors pins) :** Quad9 No Threat Blocking `9.9.9.10` — retiré de France 2026-11-24, utilisable hors de France seulement.

## Bits locaux

| Service | Bit | Pins inspirateurs |
| --- | --- | --- |
| **dns-libre** | `uncensored` | #1 + #2 + #3 (+ catalogue DoT FDN / DNSForge / ledns / bortzmeyer / Aquilenet) |
| **dns-secure** | `threat-local` | #4 (lexique denylist, filtrage **local**) |
| **site** | `lan-gateway` | #5 |

**Amonts complémentaires** : dns.sb, FDN, DNSForge Blank, ledns.eu, bortzmeyer, Aquilenet, dns0.eu, Digitale Gesellschaft, UncensoredDNS — dans `config/unbound/forward-records.conf` et `config/upstreams/uncensoring-catalog.json`.

## Ordre opérationnel

1. **dns-libre** : Unbound (DoT complémentaires) ; fallback pins **1 → 2 → 3 → 5**.
2. **dns-secure** : Blocky denylist locale ; amont Unbound (même DoT).
3. **DHCP** : DNS1 = `HOST_IP` (résolveur) ; DNS2 = `FREEBOX_DNS_1` (`185.222.222.222` SOS).

Variantes Quad9 (`.9` / `.10` / `.11` / `.12`) : [quad9.md](quad9.md).
