# WAF Security Assessment Findings

**Assessment date:** 2026-12-26
**Environment:** Isolated WAF homelab
**Assessment type:** Controlled security validation

## 1. Executive summary

The WAF deployment successfully demonstrated HTTP reverse-proxy
inspection, ModSecurity enforcement, OWASP CRS detection and
blocking, network restrictions and application access through
the WAF.

Representative SQL injection, cross-site scripting and
path-traversal test patterns were blocked.

The tested legitimate requests and selected application
workflows remained functional.

These results apply only to the documented test cases and
environment. They do not establish complete protection.

## 2. Scope

- Kali attacker: 10.77.0.10
- Ubuntu WAF defender: 10.77.0.20
- Juice Shop: juice.waf-lab.test
- DVWA: dvwa.waf-lab.test
- Isolated network: 10.77.0.0/24

Testing was restricted to the project-owned lab.

The assessment was performed against the isolated lab configuration
and the application versions installed on the assessment date.
Results should not be generalized to other deployments or versions.

## 3. WAF detection and blocking

ModSecurity was temporarily configured in DetectionOnly mode
to identify CRS matches.

It was subsequently returned to blocking mode.

| Attack category | Detection rule observed | Blocking rule | Result |
|---|---|---|---|
| SQL injection | 942100 | 949110 | HTTP 403 |
| Cross-site scripting | 941100 | 949110 | HTTP 403 |
| Path traversal | 930100 | 949110 | HTTP 403 |

The regression tests exercised all three categories against
both Juice Shop and DVWA.

Audit events confirmed inbound anomaly evaluation by CRS
rule 949110.

## 4. Legitimate traffic

The following tested input categories returned HTTP 200:

- Ordinary search text.
- Numeric parameters.
- Text containing punctuation.
- Email-like values.
- Date-like values.

No false-positive blocking was observed among these inputs.

This is not evidence that all legitimate application traffic
is free from false positives.

## 5. Application functionality

### Juice Shop

The product search API returned HTTP 200 with JSON content
and actual product records.

This confirms that the tested API request passed through
the WAF and was processed by Juice Shop.

### DVWA

The login page returned HTTP 200.

Authentication succeeded when the request included a valid
session and CSRF token.

The authenticated security page returned HTTP 200.

## 6. HTTP method assessment

| Method | Juice Shop | DVWA |
|---|---:|---:|
| GET | 200 | 200 |
| HEAD | 200 | 200 |
| POST | 200 | 200 |
| OPTIONS | 204 | 200 |
| TRACE | 405 | 405 |
| PUT | 403 | 403 |
| DELETE | 403 | 403 |
| PATCH | 403 | 403 |
| CONNECT | 405 | 405 |

The 403 responses do not independently identify the component
that rejected each method. Attribution requires correlation
with ModSecurity, NGINX and upstream logs.

No destructive request bodies were sent during these probes.

## 7. Request-body and size assessment

JSON and form request bodies were captured during temporary
audit testing.

The final configuration was restored to RelevantOnly with
audit parts ABIJDEFHZ. Request-body audit part C is not
enabled in the final configuration.

A multipart request with a total body size of 13,631,708
bytes returned HTTP 403.

The NGINX error log recorded:

`Request body limit is marked to reject the request`

The request exceeded the ModSecurity total body limit of
13,107,200 bytes and remained below the NGINX 14 MiB limit.

## 8. Network restrictions

UFW is active with default-deny incoming policy.

The isolated firewall exception permits Kali to reach the WAF on TCP
port 80. The recorded rules also permit TCP port 80 from Kali's NAT
address (192.168.122.66) to Ubuntu's NAT address (192.168.122.110).
The NAT virtual-host configuration is not included, and this second
path was not assessed.

Direct connection attempts from Kali to Ubuntu ports
3000 and 8081 timed out during testing.

These observations support the tested restrictions from Kali's
isolated interface. They do not validate the separate NAT-side HTTP
allow rule or prove that every possible network path is blocked.

## 9. Security headers and server disclosure

The tested application responses included:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Referrer-Policy: strict-origin-when-cross-origin`

Each appeared once in the tested responses.

NGINX version disclosure was disabled using `server_tokens off`.

## 10. Findings and recommendations

### F-01: Juice Shop wildcard listener

**Classification:** Defence-in-depth concern

Juice Shop listens on `*:3000`, rather than exclusively
on loopback.

UFW restricts direct inbound access, and connection attempts
from Kali timed out.

**Recommendation:** Where supported, configure Juice Shop
to bind to `127.0.0.1` and verify the listener after restart.

### F-02: HTTP-only lab endpoints

**Classification:** Lab limitation

The protected endpoints currently use HTTP.

**Recommendation:** Use HTTPS, certificate management and
appropriate transport security for production deployments.

### F-03: Limited test coverage

**Classification:** Assessment limitation

Testing covered selected attack patterns and application
requests, not every CRS category or application feature.

**Recommendation:** Expand testing to additional CRS categories,
authenticated workflows, API endpoints, uploads, rate limiting
and application-specific security controls.

### F-04: HTTP method rejection attribution

**Classification:** Informational

PUT, DELETE and PATCH returned HTTP 403, but the responsible
component was not conclusively identified for each request.

**Recommendation:** Correlate individual requests with
ModSecurity audit events, NGINX error logs and upstream
application logs before changing method restrictions.

## 11. Post-restart verification

A clean-restart verification was completed on 2026-12-26.

### Service health

The following services were restarted and confirmed active:

- NGINX.
- Juice Shop.
- Apache.
- MariaDB.

The NGINX configuration test completed successfully after the restart.

### Application availability

The following application checks passed after the restart:

| Test | Result |
|---|---|
| Juice Shop homepage through WAF | HTTP 200 |
| Juice Shop product-search API | HTTP 200 with JSON response |
| DVWA login page through WAF | HTTP 200 |

### WAF enforcement

Representative SQL injection, XSS and path-traversal regression requests were repeated against both protected applications.

| Test category | Juice Shop | DVWA |
|---|---:|---:|
| SQL injection | HTTP 403 | HTTP 403 |
| Cross-site scripting | HTTP 403 | HTTP 403 |
| Path traversal | HTTP 403 | HTTP 403 |

The tested legitimate requests continued to return HTTP 200.

### Response security headers

The post-restart responses retained the configured headers:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Referrer-Policy: strict-origin-when-cross-origin`

Each header appeared once in the tested responses.

### Backend isolation

Direct backend connection attempts from Kali to the Ubuntu defender on ports 3000, 8081 and 3306 remained unavailable.

The UFW default-deny incoming policy and the recorded TCP port 80 exceptions were retained.

These checks confirm the tested network restrictions from the Kali lab interface. They do not establish that every possible network path is inaccessible.

### Verification limitations

The restart checks cover the documented services, endpoints and test cases. They do not constitute exhaustive application security testing or prove protection against all attack techniques.

## 12. Overall conclusion

The WAF deployment demonstrated reverse-proxy inspection,
CRS detection, anomaly-based blocking, firewall segmentation
and application access through the WAF.

The tested legitimate requests remained functional.

The environment is suitable as an educational WAF homelab
and a basis for further security testing.

It is not a production security certification or a guarantee
against all web attacks.

Clean-restart verification was completed on 2026-12-26.
The documented services, application endpoints, representative
WAF regression tests, response headers and tested backend
restrictions passed the post-restart checks.
