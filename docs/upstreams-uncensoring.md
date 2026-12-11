# Catalogue amonts DNS libres / sans censure

Source de vérité machine : [`config/upstreams/uncensoring-catalog.json`](../config/upstreams/uncensoring-catalog.json).

Politique : **zéro censure politique**, **zéro parental amont**, **zéro filtre pub amont**. Ads/malware uniquement sur **dns-secure** local.

> **Changements du 11 décembre 2026** — [Rawsec, « Adopt a free uncensored DNS server now! »](https://blog.raw.pm/en/adopt-free-uncensored-dns-server/) (publié 2026-11-29) + vérifications officielles du 2026-12-11 :
> - **Mullvad DNS public est mort** (fermé le 2026-11-02) — `dns.mullvad.net` / `194.242.2.2` retirés partout.
> - **Quad9 a retiré son service de France** (effectif 2026-11-24, décision du tribunal judiciaire de Paris du 2026-10-21, demande beIN) — `9.9.9.10` n'est plus le SOS #1, c'est un dernier recours uniquement.
> - **Nouveau SOS #1 : dns.sb** (`185.222.222.222`), suivi d'AdGuard non filtré (`94.140.14.140`) puis de dns.sb alt (`45.11.45.11`).
> - Nouveaux amonts vérifiés : **FDN** (FR, DoT/DoH seulement — le port 53 est réservé aux membres FDN/FFDN depuis 2025-03), **DNSForge Blank** (DE, seul profil non filtré), **ledns.eu** (FR/UE, DoT/DoH/DoQ), **bortzmeyer.fr** (FR, DoT/DoH/DoQ expérimental), **Aquilenet** (FR, DoT/DoH), **La Contre-Voie** (FR, DoH seulement), **dns.watch** (port 53 seulement — aucun endpoint chiffré publié officiellement).

## DoT uncensoring (max)

| ID | TLS name | IPv4 | Notes |
| --- | --- | --- | --- |
| dns_sb | `dot.sb` | `185.222.222.222`, `45.11.45.11` (+ IPv6 `2a09::`, `2a11::`) | **FREEBOX_DNS_1 — SOS #1** — xTom (DE, anycast mondial), no log, no ECS, DNSSEC — pas de DoQ natif |
| fdn_ns0 | `ns0.fdn.fr` | `80.67.169.12` (+ IPv6 `2001:910:800::12`) | FDN (asso FR) — no log, DNSSEC — DoT/DoH only pour le public |
| fdn_ns1 | `ns1.fdn.fr` | `80.67.169.40` (+ IPv6 `2001:910:800::40`) | FDN (asso FR) — no log, DNSSEC — DoT/DoH only pour le public |
| dnsforge_blank | `blank.dnsforge.de` | `138.199.149.249`, `78.47.71.194` (+ IPv6) | adminForge (DE) — profil **Blank = seul non filtré** (Normal/Clean/Hard filtrent) — port DoT 853 standard, non confirmé explicitement |
| ledns | `ledns.eu` | `51.75.96.82`, `51.89.95.33`, `151.115.80.165` | Maiko Bossuyt EI (FR/UE) — no filtering, DNSSEC, DoQ `:8853` — logs opérationnels tronqués /16, 7 j |
| bortzmeyer | `dot.bortzmeyer.fr` | `193.70.85.11` (+ IPv6 `2001:41d0:302:2200::180`) | Stéphane Bortzmeyer (FR, individuel) — « ne ment pas », no log, ECS coupé — DoQ expérimental — port DoT 853 standard, non confirmé explicitement |
| aquilenet | `dns.aquilenet.fr` | `45.67.81.23` (+ IPv6 `2a0c:e300::1337`) | Aquilenet (FAI associatif FR, FFDN) — no censorship, no logs — DNSSEC non confirmé sur source officielle |
| dns0_open | `open.dns0.eu` | `193.110.81.254`, `185.253.5.254` | Tier **open** non filtré |
| digitale_gesellschaft | `dns.digitale-gesellschaft.ch` | `185.95.218.42`, `.43` | DoT-only sur FR ISP |
| uncensoreddns_anycast | `anycast.uncensoreddns.org` | `91.239.100.100` | DoT-only sur FR ISP |
| uncensoreddns_unicast | `unicast.uncensoreddns.org` | `89.233.43.71` | Copenhague |
| quad9_unsecured | `dns10.quad9.net` | `9.9.9.10`, `149.112.112.10` | **DERNIER RECOURS** — No Threat Blocking, no ECS — retiré de France 2026-11-24 |
| applied_privacy | `dot1.applied-privacy.net` | `146.255.56.98` | AT non-profit |
| libredns | `dot.libredns.gr` | `116.202.176.26` | Pas `noads` |
| lavadns | `eu1.dns.lavate.ch` | `95.217.25.217` | No log / no ECS / no filter |
| public_rdns_open | `open.public-rdns.com` | `37.27.125.213` | Tier Open |
| radeksprta | `dns.radeksprta.eu` | `80.211.208.74` | CZ |
| controld_uncensored | `uncensored.freedns.controld.com` | `76.76.2.5`, `.10.5` | Profil uncensored only |
| adguard_unfiltered | `dns-unfiltered.adguard.com` | `94.140.14.140`, `.141` | FREEBOX_DNS_2 — SOS #2 |

## DoH uncensoring

| ID | URL | Notes |
| --- | --- | --- |
| dns_sb | `https://doh.dns.sb/dns-query` | Endpoint recommandé (CDN global) ; alt. `https://doh.sb/dns-query` |
| fdn_ns0 | `https://ns0.fdn.fr/dns-query` | FDN |
| fdn_ns1 | `https://ns1.fdn.fr/dns-query` | FDN |
| dnsforge_blank | `https://blank.dnsforge.de/dns-query` | Profil Blank seulement |
| ledns | `https://ledns.eu/dns-query` | Aussi DoH3 `h3://ledns.eu/dns-query` ; par nœud `https://gra.ledns.eu/dns-query`… |
| bortzmeyer | `https://doh.bortzmeyer.fr/` | **Racine, sans `/dns-query`** (forme de l'auteur) |
| aquilenet | `https://dns.aquilenet.fr/dns-query` | Aquilenet |
| lacontrevoie | `https://doh.lacontrevoie.fr/dns-query` | **DoH seulement** (pas de DoT, pas de plain) — logs de connexion 14 j, contenu non conservé — ancienne URL `https://doh.42l.fr/dns-query` dépréciée |
| quad9_unsecured | `https://dns10.quad9.net/dns-query` | **DERNIER RECOURS** — retiré de France 2026-11-24 |
| adguard_unfiltered | `https://dns-unfiltered.adguard.com/dns-query` | AdGuard NF |
| digitale_gesellschaft | `https://dns.digitale-gesellschaft.ch/dns-query` | DG |
| dns0_open | `https://open.dns0.eu/dns-query` | dns0 open |

## Plain :53 (au-delà du SOS)

En plus du SOS (`185.222.222.222` → `94.140.14.140` → `45.11.45.11` → `9.9.9.10` en dernier recours), ces IP en clair sont vérifiées et servent dans `plain_fallback_order` : ledns.eu (`51.75.96.82`, `51.89.95.33`, `151.115.80.165`), dns.watch (`84.200.69.80`, `84.200.70.40` — aucun endpoint chiffré publié officiellement, port 53 seulement), DNSForge Blank (`138.199.149.249`, `78.47.71.194`), Aquilenet (`45.67.81.23`, gaia `185.233.100.100`, hades `185.233.100.101`), bortzmeyer (`193.70.85.11` — port 53 selon le tableau Rawsec, non confirmé explicitement sur la page de politique).

**FDN n'est PAS en clair** : depuis mars 2025, le port 53 de `80.67.169.12` / `80.67.169.40` est réservé aux membres FDN/FFDN (renforcement après une attaque) — le public n'a que DoT/DoH.

## Fallbacks plain (ordre)

1. SOS pins `185.222.222.222` → `94.140.14.140` → `45.11.45.11` (+ secondaries AdGuard `.141`, Quad9 en dernier recours)
2. ledns.eu / dns.watch / DNSForge Blank / Aquilenet / bortzmeyer (clair vérifié)
3. open.dns0 / Applied Privacy / LibreDNS / Lava / Public RDNS / CZ / Control D
4. Gateway `192.168.1.254`
5. Soft last : NextDNS `45.90.28.0`

UncensoredDNS / Digitale Gesellschaft : **pas** en plain fallback (DoT Unbound seulement).

## Exclus en primaire

Google, Cloudflare (`1.1.1.1` / Families `.2`/`.3`), OpenDNS Cisco, Quad9 Secured `9.9.9.9` + ECS `.11`/`.12`, ControlD Malware `76.76.2.1`, dns0.eu filtré / ZERO, DNS4EU Protective, CleanBrowsing, DNS Free, NextDNS profilé, AdGuard filtré. **Mullvad** (`194.242.2.2`, `dns.mullvad.net`, adblock/family) : service mort le 2026-11-02 — retiré, pas seulement exclu.

> **Cloudflare quitte la Belgique le 2 janvier 2027** ([blog Cloudflare, 10 décembre 2026](https://blog.cloudflare.com/fr-fr/1111-withdrawal-from-belgium)) : le tribunal de commerce de Bruxelles (demande DAZN / The 12th Player, astreinte 100 000 €/jour, ordonnance de mars 2025 rendue sans entendre Cloudflare, appel en cours) a ordonné à Cloudflare, Google et Cisco de bloquer des sites au niveau de leurs résolveurs publics — Cloudflare retire donc `1.1.1.1` de Belgique plutôt que de mentir. Cloudflare prévient que des utilisateurs du **nord de la France** pourraient aussi être coupés (géolocalisation IP imprécise). `1.1.1.1` était déjà exclu en primaire dans ce projet et n'est utilisé nulle part en secours actif (vérifié 2026-12-11 : seules mentions = listes d'exclusion, enregistrements locaux `one.one.one.one` et la détection d'IP LAN via `ip route get 1.1.1.1`, qui n'interroge pas Cloudflare). Ce retrait confirme l'exclusion — et le choix d'un résolveur local.

## Non intégrés (à vérifier)

- **ShaftInc.fr** (`dns.shaftinc.fr`, DoT/DoH attestés, FR) : page officielle illisible le 2026-12-11 (erreur réseau / HTTP 403) — aucune IP, URL DoH ou port vérifié. À re-vérifier avec un navigateur live avant intégration.
- **OpenNIC** : les hostnames DoT de l'article Rawsec (`dns.n4x2.com`, `jabber-germany.de`, `dot.kekew.info`) ne figurent pas sur la liste officielle (servers.opennic.org) ; 4 serveurs DE sur 5 sont « Offline », seul ns4.de (`80.153.146.105`) est « Pass », sans hostname DoT/port/URL DoH vérifiables. DoQ non implémenté selon le wiki. Intérêt réel d'OpenNIC : ses **15 TLD alternatifs** (bbs, chan, cyb, dyn, epic, geek, gopher, indy, libre, neo, null, o, oss, oz, parody, pirate) — résolution à envisager via un résolveur Tier 2, pas via ces endpoints.
- **chenu.ch** (`dns.chenu.ch`, `https://dns.chenu.ch/dns-query`) : aucune IP publiée officiellement ; le caractère « ad-blocking » n'est pas confirmé par l'opérateur (sources tierces seulement). Pas dans le catalogue sans filtrage.

Matrice Quad9 : [quad9.md](quad9.md) · paysage communauté : [public-dns-landscape.md](public-dns-landscape.md).

---

## Sources & crédits

Projets, listes et méthodes cités : **[CREDITS.md](CREDITS.md)** · site guides : [dlnraja.github.io/freebox-dns](https://dlnraja.github.io/freebox-dns/).

Article de référence de cette révision : [Rawsec — « Adopt a free uncensored DNS server now! »](https://blog.raw.pm/en/adopt-free-uncensored-dns-server/) (2026-11-29).
