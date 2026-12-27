# WAF Homelab

A virtualised Web Application Firewall (WAF) security lab built to explore, configure, validate and assess web application protection using NGINX, ModSecurity v3 and the OWASP Core Rule Set (CRS).

## Objectives

- Deploy a reverse-proxy WAF.
- Integrate ModSecurity with NGINX.
- Configure OWASP CRS in blocking mode.
- Protect intentionally vulnerable web applications.
- Test detection and blocking of representative web attacks.
- Evaluate legitimate traffic handling and false-positive behaviour.
- Apply network restrictions and security headers.
- Document findings and deployment procedures.

## Architecture

| Component | Role | Lab IP |
|---|---|---|
| Parrot OS | KVM host | 10.77.0.1 |
| Kali Linux | Attacker/test machine | 10.77.0.10 |
| Ubuntu Server | WAF defender | 10.77.0.20 |

The isolated lab network is `10.77.0.0/24`.

The Ubuntu defender hosts:

- NGINX reverse proxy
- ModSecurity v3
- OWASP CRS 3.3.8
- OWASP Juice Shop
- Damn Vulnerable Web Application (DVWA)

Protected HTTP endpoints:

- `http://juice.waf-lab.test`
- `http://dvwa.waf-lab.test`

## Security controls

- ModSecurity blocking mode enabled.
- OWASP CRS loaded with 1,855 rules.
- UFW default-deny incoming policy.
- Backend application ports restricted from direct Kali access.
- HTTP security response headers configured.
- Request-body inspection and size limits enabled.
- Relevant-event audit logging enabled.

## Validation summary

Representative SQL injection, cross-site scripting and path-traversal test patterns were blocked with HTTP 403 responses.

Tested legitimate requests returned expected responses. Juice Shop API functionality and DVWA authentication were verified through the WAF.

These results apply to the tested cases and do not establish complete protection against all attack techniques.

## Repository structure

- `configs/` — NGINX, ModSecurity, CRS and firewall snapshots.
- `docs/` — Environment, architecture, configuration, deployment, testing methodology and assessment findings.

The repository includes no test or deployment scripts or separate report artifacts; the assessment findings are documented in `docs/findings.md`.

## Limitations

- Juice Shop listens on a wildcard backend address (`*:3000`); UFW restricts direct inbound access. Loopback-only binding remains a defence-in-depth recommendation.
- The lab uses HTTP rather than production TLS.
- Testing is limited to the documented applications, network and test cases.

## Disclaimer

This project is intended for authorised security testing and educational purposes within the isolated lab environment. Do not use the testing procedures against systems without explicit permission.
