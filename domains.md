# 🌐 Phishing IoCs — Malicious Domains

**Case:** MediSure Health Network Phishing Investigation  
**Analyst:** Leonard Abanobi | Classification: TLP:CLEAR

---

## Malicious Domains

| Domain | Role | Detection | Action Taken |
|--------|------|-----------|-------------|
| `access-accsecurity.com` | Phishing sender domain — SPF FAIL | MXToolbox — SPF fail, no DKIM, DMARC permerror | Blacklisted at email gateway, firewall, DNS |
| `sign.in` | Credential-harvesting landing page | Webroot — flagged as lookalike/phishing | Blacklisted at proxy and DNS |
| `thebandalisty.com` | Hidden tracking pixel — used to confirm email opens | VirusTotal — flagged malicious | Blacklisted at DNS |

---

## Email Authentication Summary

| Check | Result | Detail |
|-------|--------|--------|
| SPF | ❌ FAIL | access-accsecurity.com does not authorise `89.144.44.41` |
| DKIM | ❌ None | No DKIM signature present in headers |
| DMARC | ❌ permerror | No valid DMARC record on sender domain |
| SpamAssassin | ❌ 6.60 | Exceeds malicious threshold |

---

## Additional Email Indicators

| Field | Value |
|-------|-------|
| From | no-reply@access-accsecurity.com |
| Reply-To | solutionteamrecognizd03@gmail.com |
| Subject | Microsoft account unusual sign in activity |
| Embedded URL | https://sign.in |
| Tracking Pixel Host | thebandalisty.com |
| Mail Hops | 4 hops — ~1 hour dwell between hop 1 and 2 (suspicious delay) |
