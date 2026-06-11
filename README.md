# 🎣 Phishing Email Investigation — MediSure Health Network

> **SOC Analyst Lab | Immersive Labs Platform**  
> Full phishing investigation into a credential-harvesting campaign targeting MediSure Health Network, a healthcare provider in California. Analysed email headers, performed SPF/DKIM/DMARC authentication checks, scanned malicious infrastructure via VirusTotal, and used Splunk to correlate proxy, firewall, and authentication logs — confirming two affected users and a likely credential compromise.

---

## 📋 Scenario Overview

MediSure's email gateway quarantined a suspicious email impersonating Microsoft with the subject **"Microsoft account unusual sign in activity"**. The SOC escalated it for full investigation.

**Risk:** High — user interaction confirmed; credential exposure likely  
**Status:** Contained — IOCs blocked, accounts remediated, enhanced monitoring active

---

## 🔍 Investigation Summary

| Check | Result |
|-------|--------|
| SPF | ❌ FAIL — sender IP `89.144.44.41` not authorised |
| DKIM | ❌ None — no signature present |
| DMARC | ❌ permerror — no valid record |
| SpamAssassin Score | 6.60 — malicious threshold exceeded |
| VirusTotal — thebandalisty.com | ❌ Flagged malicious |
| VirusTotal — sign.in | ❌ Flagged by Webroot — lookalike domain |
| User Interaction | ✅ Confirmed — Alice and Bob both clicked |
| Credential Compromise | ⚠️ Likely — Russia-based login attempt for Bob |
| Data Exfiltration | ✅ None detected |

---

## 📧 Email Indicators

| Indicator | Detail |
|-----------|--------|
| **Sender** | no-reply@access-accsecurity.com |
| **Reply-To** | solutionteamrecognizd03@gmail.com |
| **Embedded URL** | https://sign.in (credential-harvesting page) |
| **Tracking Pixel** | thebandalisty.com |
| **Tactic** | Scareware — "unusual sign-in activity" urgency lure |
| **Attachment** | None |

---

## 🌐 Indicators of Compromise (IoCs)

### Malicious Domains

| Domain | Classification |
|--------|---------------|
| `access-accsecurity.com` | Phishing sender domain — SPF fail |
| `sign.in` | Credential-harvesting landing page — Webroot flagged |
| `thebandalisty.com` | Tracking pixel domain — VirusTotal malicious |

### Malicious IP Addresses

| IP Address | Detail |
|-----------|--------|
| `89.144.44.41` | Originating phishing infrastructure — recently allocated European netblock |
| `103.225.77.255` | Adsizzler (India) — lure content delivery |

See [`iocs/`](iocs/) for full structured IoC files.

---

## 📊 Splunk Log Analysis

### Proxy Logs — User Click Confirmation

Both **Alice (10.1.5.23)** and **Bob (10.1.5.45)** browsed to `sign.in` and `access-accsecurity.com` — confirming employees clicked the phishing link.

### Firewall Logs — Direct C2 Contact

Internal hosts **10.1.5.23** and **10.1.5.89** made outbound connections to `89.144.44.41` — the originating phishing IP. The malicious infrastructure was contacted directly from MediSure's network.

### Authentication Logs — Credential Compromise

A **failed login attempt** for `bob@MediSuremed.net` from **Russia** was detected shortly after he clicked the link — strongly indicating his credentials were submitted to the phishing page.

### Scope Summary

| User | Clicked | Credential Compromise | Action |
|------|---------|----------------------|--------|
| alice@MediSuremed.net | ✅ Yes | Not detected | Password reset, MFA re-enrolment |
| bob@MediSuremed.net | ✅ Yes | ⚠️ Likely (Russia login attempt) | Password reset, MFA re-enrolment, account monitoring |

See [`splunk/`](splunk/) for Splunk queries used.

---

## 🛡️ Incident Response Actions

### Containment
- Removed all copies of the phishing email from MediSure mailboxes via Exchange transport rules
- Blacklisted all domains and IPs at email gateway, firewall, and DNS filtering layers
- Forced password resets and session revocation for Alice and Bob
- Isolated hosts `10.1.5.23`, `10.1.5.45`, `10.1.5.89` for forensic imaging

### Eradication & Remediation
- Malware scans on affected hosts — no payloads found (objective was credential harvesting only)
- Updated SIEM correlation rules for misaligned headers, missing SPF/DKIM/DMARC, and IOC traffic
- Stricter spam filtering thresholds and URL sandboxing at email gateway

### Recovery
- Re-enabled accounts after credential resets, MFA re-enrolment, and clean host confirmation
- Restored network connectivity after forensic validation
- 30-day enhanced monitoring established for both users and affected hosts

---

## 🗺️ Attack Chain

```
[Phishing Email Delivered]
  └── Impersonates Microsoft / "Unusual sign-in" urgency lure
  └── Sender: no-reply@access-accsecurity.com
  └── SPF FAIL / No DKIM / DMARC permerror

[User Interaction]
  └── Alice (10.1.5.23) → clicked sign.in / access-accsecurity.com
  └── Bob (10.1.5.45) → clicked sign.in / access-accsecurity.com

[Credential Harvesting]
  └── Bob submits credentials to phishing page

[Post-Compromise Attempt]
  └── Failed login for bob@MediSuremed.net from Russia

[Containment]
  └── IOCs blocked / accounts locked / hosts isolated
```

---

## 📁 Repository Structure

```
phishing-investigation-medisure/
├── README.md                     # This file — full investigation writeup
├── iocs/
│   ├── domains.md                # Malicious domains and classification
│   └── ip_addresses.md           # Malicious IPs and context
├── splunk/
│   └── queries.md                # Splunk SPL queries used in investigation
└── report/
    └── executive_summary.md      # Executive summary and recommendations
```

---

## 🎓 Skills Demonstrated

- Phishing email triage and header analysis
- SPF / DKIM / DMARC authentication validation (MXToolbox)
- IOC extraction and enrichment (VirusTotal, WHOIS)
- Splunk SIEM log analysis — proxy, firewall, and authentication correlation
- Incident response — containment, eradication, and recovery
- Healthcare sector security (HIPAA context, EHR risk awareness)

---

## 📚 References

- [NIST SP 800-61r2 — Incident Handling Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)
- [CISA Phishing Awareness Resources](https://www.cisa.gov/topics/cybersecurity-awareness/phishing)
- [OWASP Phishing Awareness Project](https://owasp.org/www-project-phishing-awareness/)

---

## 👤 Author

**Leonard Abanobi** — SOC Analyst in Training  
🔗 [LinkedIn](https://www.linkedin.com/in/) | 🌐 [Portfolio](https://leomez17.github.io/Cybersecurity-Portfolio/)

---

*Lab completed on the Immersive Labs platform as part of hands-on SOC Analyst training.*
