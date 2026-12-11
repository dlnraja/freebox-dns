# Quad9 — ancien SOS #1, retiré de France (2026-11-24)

> **⚠️ Retrait de France — 24 novembre 2026.** Quad9 ne sert plus les utilisateurs situés en France depuis le **24 novembre 2026** ([« Farewell, France », blog officiel Quad9, 22 octobre 2026](https://quad9.net/news/blog/au-revoir-france/)) : décision défavorable du tribunal judiciaire de Paris du **21 octobre 2026** (demande beIN) obligeant Quad9 à bloquer la résolution de noms de domaine pour les utilisateurs en France ; Quad9 refuse par principe tout blocage de contenu par DNS (~20 procédures similaires en cours en France, appel en instance). **Mullvad DNS public est mort le 2 novembre 2026** ([annonce Mullvad, 3 septembre 2026](https://mullvad.net/en/blog/shutting-down-our-public-encrypted-dns-servers-and-sponsoring-quad9-instead)).
>
> **Ce que ça change pour ce projet (2026-12-11) :**
> - **SOS #1 / FREEBOX_DNS_1 = dns.sb `185.222.222.222`** (puis AdGuard NF `94.140.14.140`, dns.sb alt `45.11.45.11`). Voir [upstreams-uncensoring.md](upstreams-uncensoring.md).
> - `9.9.9.10` / `dns10.quad9.net` reste dans le catalogue **en dernier recours uniquement** (utilisable hors de France) — plus jamais en primaire pour un public français.
> - Les **stamps DNSCrypt Quad9** (`config/dnscrypt/quad9-nofilter.stamps`) sont conservés : aucun stamp d'un autre fournisseur ne peut être inventé. Chemin DNSCrypt = legacy / dernier recours en France.
> - `scripts/quad9-ops-check.py` reste un **diagnostic** du chemin déclassé (il échoue depuis la France, c'est attendu) ; il n'est plus bloquant dans `scripts/health-check.sh`.
> - Le reste de cette page (matrice des variantes, DNSSEC, DoH HTTP/2) reste factuel pour un usage hors de France.

Références : [Services Quad9](https://docs.quad9.net/services/) · [CaptainDNS — DNS 9.9.9.9](https://www.captaindns.com/fr/blog/dns-9999-quad9) · [DoH HTTP/1.1 retirement](https://quad9.net/news/blog/doh-http-1-1-retirement/) · [comparatif publics](https://www.captaindns.com/fr/blog/public-dns-resolver-benchmark-comparison-guide).

## Choix du projet — avant le retrait (historique, ≠ état actuel)

| Rôle | Adresse | Pourquoi |
| --- | --- | --- |
| **DHCP DNS2 (SOS)** + bootstrap | **`9.9.9.10`** (`dns10.quad9.net`) | **No Threat Blocking** + **pas d’ECS** ; Internet intact si le résolveur tombe |
| **DHCP DNS1** | IP du résolveur (ce projet) | Le produit — hosts / filtres / DoT locaux |
| Filtrage malware / pubs | **local** (`dns-secure` / Blocky) | Équivalent opérationnel de Quad9 Secure, mais contrôlé chez nous |
| Amont Unbound / dns-libre | DoT `dns10.quad9.net` | Même service *unfiltered* en chiffré |

**État actuel (depuis 2026-12-11) :** DNS2 (SOS) = **`185.222.222.222`** (dns.sb) ; Quad9 `.10` = dernier recours uniquement, hors de France. Le tableau ci-dessus décrit le choix historique du projet, pas la recommandation actuelle.

CaptainDNS recommande `9.9.9.9` en prod PME et réserve `.10` au **debug**.  
Chez nous, le « Secure » est **Blocky** ; le filet DHCP doit rester **uncensored** → `.10` est volontairement le SOS de prod (pas un oubli).

**Ne jamais mélanger** `.9` et `.10` dans le même round-robin DHCP/forwarder (perte de couverture + diag impossible) — CaptainDNS + nous sommes d’accord.

## Matrice des variantes

| IPv4 | Nom | Threat | ECS | DoT / DoH | Repo |
| --- | --- | --- | --- | --- | --- |
| `9.9.9.9` | Secure | oui | non | `dns.quad9.net` | Exclu primaire |
| **`9.9.9.10`** | **No Threat Blocking** | non | non | `dns10.quad9.net` | **Dernier recours (retiré de France 2026-11-24)** |
| `9.9.9.11` | Secure + ECS | oui | oui | `dns11.quad9.net` | Exclu |
| `9.9.9.12` | No Threat + ECS | non | oui | `dns12.quad9.net` | Exclu |

Secondaires IPv4 `.10` : `149.112.112.10`.  
IPv6 `.10` : `2620:fe::10`, `2620:fe::fe:10`.

### DNSSEC

CaptainDNS (déc. 2025) notait encore « pas de DNSSEC » sur `.10`.  
**Depuis le 15 juin 2026**, Quad9 valide DNSSEC sur **toutes** les adresses (y compris `.10`) → `SERVFAIL` si zone cassée.  
Pour un test *non-validating*, utiliser AdGuard NF (hors Quad9).

### ECS

Ne basculer vers `.11` / `.12` **que** si un vrai problème CDN/géoloc est prouvé. Nous restons sans ECS.

## Pattern forwarder (aligné CaptainDNS — historique, voir encadré en tête de page)

```text
Clients LAN  →  DHCP : DNS1=IP_RESOLVEUR  DNS2=185.222.222.222 (dns.sb, SOS actuel)
IP_RESOLVEUR →  dns-libre / Blocky  →  Unbound (cache)
Unbound      →  DoT 185.222.222.222@853#dot.sb (+ catalogue)
```

Bénéfices rappelés par CaptainDNS : chiffrement sortant, cache local, point de contrôle unique.

## DoH Quad9 : HTTP/2 obligatoire

Depuis le **15 décembre 2025**, Quad9 n’accepte plus DoH en **HTTP/1.1** ([annonce](https://quad9.net/news/blog/doh-http-1-1-retirement/)).

- Clients DoH → Quad9 : **HTTP/2+** (dnsproxy / navigateurs OK ; MikroTik DoH legacy = basculer DoT).
- Fallback sûr : **DoT** `tls://dns10.quad9.net` (déjà dans `dns-libre.yaml`).

```bash
curl --http2 -I https://dns10.quad9.net/dns-query
python3 scripts/quad9-ops-check.py
```

## Tests opérationnels (CaptainDNS)

| Test | Commande / outil | Attendu |
| --- | --- | --- |
| Suis-je sur Quad9 ? | <https://on.quad9.net> | Page confirme Quad9 |
| Protocole réel | `dig +short txt proto.on.quad9.net.` | `do53-udp` / `dot` / `doh` / … |
| Blocage Secure | `dig @9.9.9.9 isitblocked.org` | NXDOMAIN + `AUTHORITY: 0` = block Quad9 |
| SOS unfiltered | `dig @9.9.9.10 isitblocked.org` | Doit **résoudre** (pas de threat block) — **hors de France seulement** : depuis la France, Quad9 ne sert plus (retrait 2026-11-24), un échec ici est attendu |
| Suite repo | `python3 scripts/quad9-ops-check.py` | Rapport JSON — diagnostic du chemin déclassé, non bloquant |

Windows : `Resolve-DnsName -Type txt proto.on.quad9.net.`

## Config projet (rappel — état actuel 2026-12-11)

```text
Freebox / routeur DHCP  →  DNS1 = IP résolveur · DNS2 = 185.222.222.222 (+ optionnel 45.11.45.11 en 3ᵉ pin lab)
Unbound DoT   →  185.222.222.222@853#dot.sb (+ catalogue)
dns-libre FB  →  https://doh.dns.sb/dns-query  puis  tls://dot.sb
Quad9 (.10)   →  dernier recours uniquement (retiré de France)
```

Voir [public-dns-landscape.md](public-dns-landscape.md) · [encrypted-dns.md](encrypted-dns.md) · [dns-pins.md](dns-pins.md).
