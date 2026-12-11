# Client encrypted DNS profiles (generated)

Host: `192.168.1.71`  
Transports: **Do53 · DoH · DoT · DoQ · DNSCrypt** — [docs/encrypted-dns.md](../../../docs/encrypted-dns.md)

| Mode | Plain (Do53) | DoH | DoT |
| --- | --- | --- | --- |
| **uncensored** | `192.168.1.71:5356` | `https://192.168.1.71:8453/dns-query` | `tls://192.168.1.71:8853` |
| **malware** | `192.168.1.71:5357` | `https://192.168.1.71:8445/dns-query` | `tls://192.168.1.71:8855` |
| **antipub** | `192.168.1.71:5358` | `https://192.168.1.71:8446/dns-query` | `tls://192.168.1.71:8856` |
| **secure** | `192.168.1.71:5354` | `https://192.168.1.71:8444/dns-query` | `tls://192.168.1.71:8854` |

| Extra | Endpoint |
| --- | --- |
| **DoQ** (uncensored) | `quic://192.168.1.71:8853` |
| **DNSCrypt proxy** | `192.168.1.71:5359` (Do53→DNSCrypt→Quad9 nofilter, last resort — Quad9 withdrawn from France 2026-11-24) |
| **DNSCrypt server** | `192.168.1.71:8443` / `dnscrypt-stamp.txt` (after `scripts/dnscrypt-server-init.sh`) |

## Freebox OS / Wi-Fi

1. DHCP (après health VM) : DNS1=`185.222.222.222` (SOS), DNS2=`192.168.1.71` (**VM Freebox** uncensored `:53` — pas le PC).
2. Choix de mode : coller l’URL DoH du tableau (navigateur / app).
3. iOS/macOS : `apple-doh-<mode>.mobileconfig`.
4. Firefox : `firefox-policies-<mode>.json`.
5. Trust `certs/server.crt` (auto-signé LAN).
6. DNSCrypt : voir [config/dnscrypt/README.md](../../dnscrypt/README.md).

Host `192.168.1.71` = IP de la **VM freebox-dns** sur Freebox OS.  
Wi‑Fi : voir docs/wifi-lan.md

Regenerate: `HOST_IP=<vm> python3 scripts/generate-client-profiles.py`
