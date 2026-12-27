# WAF Configuration Reference

## 1. NGINX

The isolated virtual hosts are defined in:

configs/nginx/waf-lab-isolated.conf

The two protected hostnames are:

- juice.waf-lab.test
- dvwa.waf-lab.test

Both use TCP port 80 on 10.77.0.20.

The isolated listener's default server closes connections with
unrecognized Host headers using NGINX's non-standard 444 code rather
than routing them to an application.

The Juice Shop upstream is 127.0.0.1:3000.
The DVWA upstream is 127.0.0.1:8081.

The Juice Shop process itself listens on a wildcard
address. The loopback upstream setting does not change
the process's actual socket binding.

## 2. ModSecurity

Global ModSecurity configuration:

/etc/nginx/modsecurity.conf

The isolated lab uses:

/etc/nginx/modsecurity_waf_lab.conf

The isolated configuration includes the global ModSecurity
configuration and OWASP CRS setup and rule files.

Important effective settings:

| Setting | Value |
|---|---|
| SecRuleEngine | On |
| SecRequestBodyAccess | On |
| SecRequestBodyLimit | 13107200 |
| SecRequestBodyNoFilesLimit | 131072 |
| SecRequestBodyLimitAction | Reject |
| SecAuditEngine | RelevantOnly |
| SecAuditLogParts | ABIJDEFHZ |

## 3. OWASP CRS

CRS version: 3.3.8

Recorded effective settings:

| Setting | Value |
|---|---|
| Paranoia level | 1 |
| Inbound anomaly threshold | 5 |
| Outbound anomaly threshold | 4 |
| Loaded local rules | 1,855 |

The CRS blocking evaluation rule 949110 denies requests
when the inbound anomaly score reaches the configured
threshold.

No broad CRS exclusions or reduced anomaly thresholds
are part of the documented final configuration.

## 4. Request size controls

NGINX isolated virtual hosts:

client_max_body_size 14m;

ModSecurity:

- Total request-body limit: 13,107,200 bytes.
- Non-file request-body limit: 131,072 bytes.
- Oversized request-body action: Reject.

The limits serve different purposes. NGINX applies its
request-body limit independently of ModSecurity.

## 5. Response security headers

Both isolated virtual hosts configure:

- X-Content-Type-Options: nosniff
- X-Frame-Options: SAMEORIGIN
- Referrer-Policy: strict-origin-when-cross-origin

The tested responses contained each header once.

## 6. Firewall

UFW default policy:

- Incoming: deny
- Outgoing: allow
- Routed: deny

The recorded rules allow TCP port 80 from 10.77.0.10 to 10.77.0.20
on the isolated interface. They also allow TCP port 80 from Kali's
NAT address (192.168.122.66) to Ubuntu's NAT address
(192.168.122.110). The NAT virtual-host configuration is not included,
so the service reachable through that second rule is unverified.

The recorded firewall snapshots are under configs/firewall/.

## 7. Audit logging

ModSecurity audit logging uses RelevantOnly.

The configured audit parts are:

ABIJDEFHZ

Request-body part C is not enabled in the final configuration.
This reduces the risk of retaining sensitive submitted data.

## 8. Configuration validation

The captured NGINX validation output dated 2026-12-26 reports success
and 1,855 locally loaded rules. It predates the default-server addition
in the current isolated NGINX snapshot; that updated snapshot has not
been validated in a privileged runtime.

The ModSecurity connector reported:

0 inline rules / 1,855 local rules / 0 remote rules

See `config-validation.txt` in this directory for the captured
validation output.
