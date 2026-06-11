# Executive Summary — MediSure Phishing Investigation

**Organisation:** MediSure Health Network  
**Analyst:** Leonard Abanobi  
**Classification:** TLP:CLEAR

---

## Incident Overview

MediSure's email gateway quarantined a phishing email impersonating Microsoft with the subject "Microsoft account unusual sign in activity." Full investigation confirmed a credential-harvesting campaign with two confirmed affected users, one likely credential compromise, and direct network contact with phishing infrastructure.

---

## Key Findings

| Finding | Detail |
|---------|--------|
| Phishing confirmed | SPF FAIL, no DKIM, DMARC permerror, SpamAssassin score 6.60 |
| Malicious infrastructure | 2 IPs, 3 domains — all flagged by VirusTotal/Webroot |
| Users affected | Alice and Bob both clicked phishing links (confirmed via Splunk proxy logs) |
| Credential exposure | Bob's credentials likely submitted — Russia-based failed login attempt detected |
| Data exfiltration | None detected |
| Hosts requiring remediation | 10.1.5.23, 10.1.5.45, 10.1.5.89 |

---

## Risk Assessment

| CIA Pillar | Impact | Notes |
|-----------|--------|-------|
| Confidentiality | Moderate | Credential exposure mitigated via resets and MFA |
| Integrity | Low | No evidence of tampered records |
| Availability | None | No downtime recorded |
| Residual Risk | Low | Pending 30-day monitoring period completion |

---

## Actions Taken

| Phase | Action |
|-------|--------|
| Containment | Email purged from all mailboxes; IOCs blacklisted; accounts locked; hosts isolated |
| Eradication | Malware scans — clean; SIEM rules updated; email gateway hardened |
| Recovery | Accounts re-enabled post MFA reset; hosts restored after forensic validation |
| Monitoring | 30-day enhanced Splunk alerting for both users and affected hosts |

---

## Recommendations

**Immediate:**
- Enforce MFA / Conditional Access for all users
- Implement URL sandboxing and detonation at email gateway
- Add external sender tagging to all inbound emails
- Deploy lookalike-domain detection rules in SIEM

**Short-Term (≤7 days):**
- Review O365/Azure audit logs, OAuth consents, and App Registrations for Bob's account
- Conduct phishing awareness training targeting scareware lure recognition
- Integrate healthcare threat intelligence feeds into Splunk

**Ongoing:**
- Splunk alerts for: click-through to lookalike domains, impossible-travel logins, mass URL-deny events, new inbox rules or OAuth consents

---

*Classification: TLP:CLEAR*
