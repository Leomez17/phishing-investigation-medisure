# 🌐 Phishing IoCs — Malicious IP Addresses

**Case:** MediSure Health Network Phishing Investigation  
**Analyst:** Leonard Abanobi | Classification: TLP:CLEAR

---

## Malicious IPs

| IP Address | Role | Context | Action Taken |
|-----------|------|---------|-------------|
| `89.144.44.41` | Phishing email origin / C2 | Recently allocated European netblock; commonly abused in phishing infrastructure. SPF check confirms this IP sent the phishing email. Internal hosts connected directly to this IP. | Blacklisted at firewall and email gateway |
| `103.225.77.255` | Lure content delivery | Belongs to Adsizzler (India); used to serve lure content within the phishing page. | Blacklisted at firewall and DNS |

---

## Affected Internal Hosts

| Internal IP | User | Activity Confirmed |
|------------|------|-------------------|
| `10.1.5.23` | alice@MediSuremed.net | Proxy: clicked phishing links. Firewall: connected to 89.144.44.41 |
| `10.1.5.45` | bob@MediSuremed.net | Proxy: clicked phishing links. Auth: Russia-based login attempt post-click |
| `10.1.5.89` | Unknown | Firewall: connected to 89.144.44.41 |

---

## Blocking Recommendations

Block all four IOC IPs/domains at:
- **Email gateway** — prevent delivery of future emails from this infrastructure
- **Perimeter firewall** — block outbound connections to attacker IPs
- **DNS filtering** — prevent internal resolution of phishing domains
- **Proxy** — block browsing to credential-harvesting URLs
