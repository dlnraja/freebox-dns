# DHCP Freebox (option) — filet SOS

Sans Freebox : même logique sur tout routeur — [wifi-lan.md](wifi-lan.md).

| Rôle | Valeur |
| --- | --- |
| **DNS1** | IP LAN du résolveur (`dns-libre` `:53`) |
| **DNS2** | `185.222.222.222` (dns.sb — SOS, sans filtrage) |
| DNS3 (optionnel) | `94.140.14.140` (AdGuard Non-filtering) |

> Quad9 `9.9.9.10` (ancien SOS) ne sert plus les utilisateurs en France depuis le 2026-11-24 ; Mullvad `194.242.2.2` est mort depuis le 2026-11-02. Voir [upstreams-uncensoring.md](upstreams-uncensoring.md).

UncensoredDNS (`91.239.100.100`) et Digitale Gesellschaft : **DoT uniquement** sur certains FAI — ne pas les mettre en DHCP.

Transports chiffrés vers le résolveur (pas dans le DHCP) : DoH `:8453` / `:8444`, DoT `:853`, DoQ, DNSCrypt — [encrypted-dns.md](encrypted-dns.md).
