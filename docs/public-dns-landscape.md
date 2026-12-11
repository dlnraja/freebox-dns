# Paysage DNS public — synthèse communauté & benchmarks

Sources : fil [r/dns — 1.1.1.1 vs 9.9.9.9 vs OpenDNS](https://www.reddit.com/r/dns/comments/1fv5f9u/what_dns_do_you_recommend_1111_vs_9999_vs_opendns/) (oct. 2024) + liens cités + benchmarks Nexxwave 2024/2025.

Machine-readable : [`config/upstreams/community-dns-landscape.json`](../config/upstreams/community-dns-landscape.json).

## Verdict pour freebox-dns

Le consensus du fil **ne change pas** notre architecture — il la **valide** :

| Conseil communauté | Mapping freebox-dns |
| --- | --- |
| Filtrer **en local** (Pi-hole / Blocky / AdGuard Home) | `dns-secure` + Blocky gravity |
| Unbound en amont / cache | Unbound + `forward-first` DoT |
| Filet si le résolveur tombe | DHCP **DNS2** = **`185.222.222.222`** (dns.sb, no filtering, no logs) |
| Résolveur du salon | DHCP **DNS1** = IP Pi / VM / Windows |
| Malware **distant** (`.9`, `1.1.1.2`, ControlD malware…) | **Non** en primaire — on filtre **ici** |
| Cloudflare / OpenDNS / parental | **Exclus** en primaire |

Pourquoi pas `9.9.9.9` en SOS ? Le fil le recommande pour le **blocage malware distant**. Nous voulons un SOS **uncensored** (Internet intact si la VM est down) ; le malware reste sur `dns-secure`. Détail : [quad9.md](quad9.md). Depuis le **24 novembre 2026**, Quad9 ne sert plus les utilisateurs en France (retrait, décision du tribunal judiciaire de Paris) : le SOS est désormais **dns.sb `185.222.222.222`**, Quad9 `.10` n'est plus qu'un dernier recours hors de France.

## CaptainDNS (déc. 2025 / janv. 2026)

Articles : [DNS Quad9 9.9.9.9](https://www.captaindns.com/fr/blog/dns-9999-quad9) · [comparatif publics](https://www.captaindns.com/fr/blog/public-dns-resolver-benchmark-comparison-guide).

| Conseil CaptainDNS | Mapping freebox-dns |
| --- | --- |
| Forwarder local + DoT vers Quad9 | Unbound / dns-libre → `dot.sb` (Quad9 retiré de France 2026-11-24 — voir [quad9.md](quad9.md)) |
| Ne pas mélanger `.9` et `.10` | DHCP SOS = **dns.sb** ; Quad9 `.10` en dernier recours seulement |
| `.10` = debug pour PME Secure | Chez nous, le SOS uncensor est **dns.sb** (Quad9 déclassé 2026-12-11) |
| Tests `proto.on.quad9.net` / `isitblocked.org` | `scripts/quad9-ops-check.py` (diagnostic du chemin déclassé) |
| DoH HTTP/2 depuis 2025-12-15 | Vérifié dans le script + fallback DoT |
| Cas « geek sans filtrage » → Quad9 unfiltered | Exactement notre SOS + `dns-libre` — avec **dns.sb** depuis 2026-12-11 |

## Rawsec (nov. 2026) — le paysage a changé

Article : [Rawsec — « Adopt a free uncensored DNS server now! »](https://blog.raw.pm/en/adopt-free-uncensored-dns-server/) (2026-11-29). C'est la source de la révision du catalogue du 2026-12-11 ([upstreams-uncensoring.md](upstreams-uncensoring.md)) :

| Fait (vérifié sur source officielle le 2026-12-11) | Conséquence projet |
| --- | --- |
| Mullvad DNS public fermé le 2026-11-02 | `dns.mullvad.net` / `194.242.2.2` retirés partout |
| Quad9 retiré de France le 2026-11-24 | `9.9.9.10` déclassé en dernier recours ; SOS = dns.sb |
| OpenDNS a quitté la France en 2024 | Déjà exclu primaire (parental / Cisco) |
| FDN (FR, asso) — DoT/DoH, sans filtrage | Intégré DoT/DoH — **pas** en clair (port 53 réservé aux membres depuis 2025-03) |
| dns.sb (DE, xTom) — sans filtrage | **Nouveau SOS #1** (`185.222.222.222`) + DoT/DoH |
| DNSForge Blank (DE) — seul profil non filtré | Intégré (Normal/Clean/Hard filtrent — hors catalogue) |
| ledns.eu (FR/UE), bortzmeyer.fr (FR), Aquilenet (FR), La Contre-Voie (FR, DoH seulement) | Intégrés DoT/DoH |
| dns.watch (DE) — sans filtrage, sans log | Intégré en clair `:53` seulement (aucun endpoint chiffré publié officiellement) |
| ShaftInc.fr, OpenNIC (endpoints DE), chenu.ch | **Non intégrés** — endpoints non vérifiables sur source officielle (voir [upstreams-uncensoring.md](upstreams-uncensoring.md)) |
| Google / Cloudflare / Yandex / CZ.NIC ODVR / AliDNS / DNS4All.eu | Neutres / à ne pas promouvoir en primaire (confiance, vie privée, filtrage UE) |

## Cloudflare quitte la Belgique (2 janvier 2027) — et le nord de la France est concerné

Signalé via le fil X de [@KuptoKosmos](https://x.com/KuptoKosmos/status/2131050636380664236) (10 décembre 2026) — le post principal partage le billet Cloudflare, la réponse de [@noraj_rawsec](https://x.com/noraj_rawsec) partage l'article Rawsec ci-dessus.

| Fait | Source |
| --- | --- |
| Cloudflare cesse de proposer `1.1.1.1` aux utilisateurs situés en **Belgique** à partir du **2 janvier 2027** | [blog.cloudflare.com — « Le retrait forcé de 1.1.1.1 par Cloudflare en Belgique »](https://blog.cloudflare.com/fr-fr/1111-withdrawal-from-belgium) (10 déc. 2026) |
| Tribunal de commerce de Bruxelles (francophone), à la demande de DAZN et The 12th Player : ordre de bloquer des sites au niveau des résolveurs publics de Cloudflare, Google et Cisco, astreinte **100 000 €/jour** | idem ; aussi [tinynews.be — « Cloudflare coupe son DNS en Belgique : quel impact ? »](https://tinynews.be/) |
| Ordonnance de **mars 2025** rendue *sur requête*, sans entendre Cloudflare (notifié en avril) ; appel en cours, retrait au moins temporaire | idem |
| **Nord de la France** : des utilisateurs de `1.1.1.1` situés dans le nord de la France (ou le sud des Pays-Bas) pourraient être coupés à cause de la géolocalisation IP imprécise | idem |
| Cloudflare Zero Trust / WARP ne sont pas concernés | idem |

**Conséquence projet :** `1.1.1.1` était déjà dans `exclude_as_primary` et n'est utilisé nulle part en secours actif (vérifié 2026-12-11). Ce retrait confirme l'exclusion et, comme le retrait de Quad9 de France, justifie le résolveur local : les grands résolveurs publics disparaissent pays par pays dès qu'un tribunal exige un blocage DNS. Voir [resilience.md](resilience.md).

## Projets voisins et pistes (fil X, décembre 2026)

- **[dns-souverain](https://github.com/Patart50/dns-souverain)** ([dns-souverain.fr](https://dns-souverain.fr)) : projet frère auto-hébergé — résolveur récursif local, Pi-hole + Unbound, requêtes directes aux racines ICANN, DNSSEC locale, script Debian/Ubuntu, Docker. Attention si vous le lisez : son article propose du DoT vers Quad9 ou Mullvad en option — les deux sont morts ou retirés depuis (voir ci-dessus). Crédit : [CREDITS.md](CREDITS.md).
- **BIND9 sur Raspberry Pi** : autre moteur local possible, cité comme alternative — le projet reste sur **Unbound** (aucun moteur ajouté).
- **Unbound en auto-hébergement** et **Pi-hole + Unbound** : c'est déjà le cœur de ce projet (Unbound + Blocky) — rien à changer.
- **DNS décentralisés** : notion évoquée dans le fil, sans service concret — piste future seulement, aucune config.
- **Récap Quad9 du 24 novembre 2026** ([@KuptoKosmos](https://x.com/KuptoKosmos/status/2125348604994900394)) : Paris exige que Quad9 mente pour la France, astreinte beIN Sports, départ de Quad9 — corrobore le retrait de France ; les 4 liens de ce récap n'ont pas pu être résolus (tronqués par X), ils ne sont pas cités ici.

## Mentions dominantes du fil (ordre approx.)

Quad9 → AdGuard / NextDNS → Cloudflare `1.1.1.x` → Unbound / Pi-hole → Control D → OpenDNS (souvent dernier).

## Matrice « ce que les gens comparent »

| Produit | IPs typiques | Threat / parental | Verdict projet |
| --- | --- | --- | --- |
| Quad9 Secure | `9.9.9.9` | malware distant | Exclu primaire ; listes locales à la place |
| Quad9 No Threat | **`9.9.9.10`** | aucun filtre | **Dernier recours** — retiré de France 2026-11-24 (SOS #1 jusqu'en 2026-12-11) |
| dns.sb | `185.222.222.222` | aucun filtre (sauf obligations légales) | **SOS #1** depuis 2026-12-11 |
| FDN | `ns0/ns1.fdn.fr` (DoT/DoH) | aucun filtre | DoT/DoH — port 53 réservé aux membres |
| Cloudflare | `1.1.1.1` | aucun | Exclu (centralisation, ECS signalé, incidents) |
| CF Families malware | `1.1.1.2` | malware | Exclu (filtre distant + US) |
| CF Families adult | `1.1.1.3` | malware + adult | Exclu (parental) |
| OpenDNS (Cisco) | `208.67.222.222` | catégories / FamilyShield | Exclu (parental / Cisco) |
| Control D Malware | `76.76.2.1` | malware (bench top) | Réf. perf listes — pas amont libre |
| Control D Uncensored | `76.76.2.5` | aucun | Déjà dans catalogue DoT |
| dns0.eu (filtré) | `193.110.81.0` | malware | Exclu ; on utilise **open.dns0.eu** |
| dns0.eu ZERO | zero.dns0.eu | malware agressif | Exclu |
| DNS4EU Protective | `86.54.11.1` | malware UE | Exclu primaire (filtre) |
| CleanBrowsing Security | `185.228.169.9` | security/family | Exclu |
| NextDNS | `45.90.28.0` | profil cloud | Lexique only — soft last resort |

## Benchmarks malware (Nexxwave)

| Année | Top blockers (domaine malveillant) | Lien |
| --- | --- | --- |
| 2025 | ControlD ≈100 %, dns0.eu ≈99 %, Quad9 ≈97 %, CF Families ≈96 %, DNS4EU ≈95 % | [nexxwave 2025](https://techblog.nexxwave.eu/public-dns-malware-filters-to-be-tested-in-2025/) |
| 2024 | ControlD, dns0, Quad9 en tête ; CF Families variable | [2024](https://techblog.nexxwave.eu/public-dns-malware-filters-tested-in-2024/) · [sept 2024](https://techblog.nexxwave.eu/public-dns-malware-filters-tested-in-september-2024/) |

**Lecture pour nous :** ces scores motivent des **listes locales solides** (URLhaus, HaGeZi TIF, etc. dans Blocky), pas de basculer le DHCP vers ControlD/Quad9 Secured.

## Liens utiles sortis du fil

| Lien | Intérêt |
| --- | --- |
| [CaptainDNS — Quad9](https://www.captaindns.com/fr/blog/dns-9999-quad9) | Opérations, tests, DoH HTTP/2, pièges mélange `.9`/`.10` |
| [CaptainDNS — comparatif](https://www.captaindns.com/fr/blog/public-dns-resolver-benchmark-comparison-guide) | Cas d’usage (geek / sécurité / famille / PME) |
| [Quad9 DoH HTTP/1.1 retirement](https://quad9.net/news/blog/doh-http-1-1-retirement/) | HTTP/2 obligatoire pour DoH Quad9 |
| [Quad9 forwarder best practices](https://docs.quad9.net/Quad9_For_Organizations/DNS_Forwarder_Best_Practices/) | Cache, dual IP, IPv6 ; DNSSEC/QNAME si *uniquement* Quad9 en forward |
| [Pi-hole + Unbound](https://docs.pi-hole.net/guides/dns/unbound/) | Même schéma que Blocky → Unbound |
| [Blocky](https://github.com/0xERR0R/blocky) | Notre filtre |
| [Control D free DNS](https://controld.com/free-dns) | Profils dont uncensored / malware |
| [dns0.eu ZERO](https://www.dns0.eu/de/zero) | Variante filtrée (≠ open) |
| [RFC 7816](https://datatracker.ietf.org/doc/html/rfc7816) | QNAME minimization (récursion) |
| [Phishing DNS filters (Medium)](https://medium.com/@nykolas.z/phishing-protection-comparing-dns-security-filters-9d5a09849b91) | Comparatif historique Quad9 vs CF vs OpenDNS |
| [trinib AdGuard+Unbound+DNScrypt](https://github.com/trinib/AdGuard-WireGuard-Unbound-DNScrypt) | Recette homelab voisine |

## Pratiques opérationnelles retenues

1. **Toujours deux DNS DHCP** (SOS + VM) — jamais la seule IP locale.
2. **Mesurer chez soi** (latence FR ≠ US) : [GRC DNS Benchmark](https://www.grc.com/dns/benchmark.htm) cité dans le fil.
3. **Ne pas mélanger** filtre distant + filtre local sans le savoir (double NXDOMAIN / faux positifs).
4. Cloudflare `1.1.1.1` envoie de l’**ECS** (signalé dans le fil) → mauvais fit privacy pour un SOS uncensoring.

Voir aussi [dns-analysis.md](dns-analysis.md) · [upstreams-uncensoring.md](upstreams-uncensoring.md) · [quad9.md](quad9.md) · [filtering.md](filtering.md).
