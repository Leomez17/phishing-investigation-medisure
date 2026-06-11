# 🔎 Splunk SPL Queries — MediSure Phishing Investigation

**Platform:** Splunk (Free Version)  
**Purpose:** Correlate proxy, firewall, and authentication logs against phishing IOCs

---

## Query 1 — Proxy Logs: User Click Detection

Identify internal users who browsed to phishing domains.

```spl
index=proxy_logs
(dest_domain="sign.in" OR dest_domain="access-accsecurity.com" OR dest_domain="thebandalisty.com")
| stats count by src_ip, dest_domain, _time
| sort -_time
```

**Finding:** Alice (10.1.5.23) and Bob (10.1.5.45) both accessed `sign.in` and `access-accsecurity.com`.

---

## Query 2 — Firewall Logs: Direct C2 Contact

Identify internal hosts that made outbound connections to phishing infrastructure IPs.

```spl
index=firewall_logs
(dest_ip="89.144.44.41" OR dest_ip="103.225.77.255")
| stats count by src_ip, dest_ip, dest_port, action, _time
| sort -_time
```

**Finding:** 10.1.5.23 and 10.1.5.89 connected directly to `89.144.44.41`.

---

## Query 3 — Authentication Logs: Suspicious Login Detection

Identify login attempts from unusual geolocations for affected users shortly after click events.

```spl
index=auth_logs
(user="alice@MediSuremed.net" OR user="bob@MediSuremed.net")
| eval is_suspicious=if(country!="United States", "YES", "NO")
| where is_suspicious="YES"
| table _time, user, src_ip, country, action, result
| sort -_time
```

**Finding:** Failed login for `bob@MediSuremed.net` from Russia shortly after click event.

---

## Query 4 — Aggregated IOC Correlation (All Log Sources)

Correlate all phishing IOCs across proxy, firewall, and auth logs to determine full user scope.

```spl
index=* (
  dest_domain="sign.in" OR
  dest_domain="access-accsecurity.com" OR
  dest_domain="thebandalisty.com" OR
  dest_ip="89.144.44.41" OR
  dest_ip="103.225.77.255"
)
| stats dc(index) as sources_hit, values(index) as log_sources, count by src_ip
| sort -count
```

**Finding:** Only Alice (10.1.5.23) and Bob (10.1.5.45) showed IOC hits across all sources.

---

## Query 5 — Post-Incident Monitoring Alert

Ongoing Splunk alert to detect suspicious logins and new IOC traffic after remediation.

```spl
index=auth_logs OR index=proxy_logs OR index=firewall_logs
(
  (index=auth_logs (user="alice@MediSuremed.net" OR user="bob@MediSuremed.net") country!="United States")
  OR
  (dest_domain="sign.in" OR dest_domain="access-accsecurity.com" OR dest_domain="thebandalisty.com")
  OR
  (dest_ip="89.144.44.41" OR dest_ip="103.225.77.255")
)
| stats count by src_ip, user, dest_domain, dest_ip, country, _time
| sort -_time
```

**Purpose:** Fires if any IOC traffic resumes or if Bob/Alice accounts show anomalous login behaviour during the 30-day monitoring window.

---

## Query 6 — Email Gateway: Phishing Campaign Scope

Identify all MediSure mailboxes that received the phishing email.

```spl
index=email_gateway
(sender="no-reply@access-accsecurity.com" OR subject="Microsoft account unusual sign in activity")
| stats count by recipient, sender, subject, _time
| sort -_time
```

**Purpose:** Ensures all recipients are identified so the email can be purged and users notified.
