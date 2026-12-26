# WAF Homelab Architecture

## 1. Overview

The WAF homelab is a virtualised web application security environment
hosted on Parrot OS using KVM/QEMU and managed through virt-manager.

It consists of three principal systems:

- Parrot OS: virtualisation host.
- Kali Linux: attacker and security testing workstation.
- Ubuntu Server: WAF defender and application host.

The lab uses an isolated libvirt network to separate security testing
traffic from the ordinary NAT network.

## 2. Network topology

### Isolated network

| Property | Value |
|---|---|
| Network name | waf-lab |
| Subnet | 10.77.0.0/24 |
| Host bridge | virbr1 |
| Host bridge address | 10.77.0.1 |
| Kali interface | eth1 |
| Kali address | 10.77.0.10 |
| Ubuntu interface | enp7s0 |
| Ubuntu address | 10.77.0.20 |

### NAT interfaces

| System | Interface | Address |
|---|---|---|
| Kali | eth0 | 192.168.122.66 |
| Ubuntu | enp1s0 | 192.168.122.110 |

The NAT interfaces provide ordinary network connectivity.
The isolated lab interfaces carry WAF assessment traffic.

Neither lab interface uses the NAT interface as its default gateway.

## 3. Logical architecture

```text
                 Parrot OS Host
              KVM / QEMU / libvirt
                       |
                waf-lab network
                 10.77.0.0/24
                       |
          +------------+------------+
          |                         |
     Kali Linux                Ubuntu Server
     10.77.0.10                10.77.0.20
     Attacker                  WAF Defender
          |                         |
          | HTTP requests            |
          +------------------------>|
                                    |
                              UFW Firewall
                                    |
                              NGINX :80
                                    |
                              ModSecurity
                                    |
                            OWASP CRS 3.3.8
                                    |
                          Reverse Proxy Routing
                              /             \
                             /               \
                    Juice Shop             DVWA
                    127.0.0.1:3000       127.0.0.1:8081
                    (wildcard listener)  Apache loopback

Note: Juice Shop currently listens on a wildcard address (*:3000).
The diagram shows its configured reverse-proxy upstream, not its
actual socket binding. UFW restricts direct inbound access.

## 4. Request flow
1. Kali resolves the protected application hostname to 10.77.0.20.
2. Kali sends an HTTP request to the Ubuntu defender on TCP port 80.
3. UFW permits the configured lab traffic from Kali.
4. NGINX selects the virtual host using the HTTP Host header.
5. ModSecurity processes the request.
6. OWASP CRS evaluates the request against its loaded rules.
7. Requests exceeding the configured inbound anomaly threshold
   are denied.
8. Permitted requests are forwarded to the appropriate backend.
9. NGINX returns the application response to Kali.

## 5. Security boundaries

### Network boundary
The isolated libvirt network separates lab traffic from the
ordinary NAT network.

### Firewall boundary
UFW uses a default-deny incoming policy. Explicit exceptions
permit the required WAF HTTP traffic.

### Application boundary
NGINX exposes the protected applications through virtual hosts.
The backend application ports are not intentionally exposed
to the attacker VM.

### Inspection boundary
ModSecurity and OWASP CRS inspect HTTP requests before proxying
them to the applications.

## 6. Protected applications
| Application | Backend	| Public lab endpoint |
|---|---|---|
| OWASP Juice Shop | 127.0.0.1:3000 upstream | juice.waf-lab.test |
| DVWA	| 127.0.0.1:8081 upstream | dvwa.waf-lab.test |

Juice Shop has a wildcard listener despite the loopback upstream
address. This is documented as a defence-in-depth limitation.

## 7. Security controls
- NGINX reverse proxy.
- ModSecurity v3 in blocking mode.
- OWASP CRS 3.3.8.
- CRS paranoia level 1.
- Inbound anomaly threshold 5.
- Request-body inspection enabled.
- ModSecurity request-body limit: 13,107,200 bytes.
- ModSecurity non-file request-body limit: 131,072 bytes.
- NGINX client body limit: 14 MiB on isolated virtual hosts.
- UFW default-deny incoming policy.
- Relevant-event ModSecurity audit logging.
- X-Content-Type-Options: nosniff.
- X-Frame-Options: SAMEORIGIN.
- Referrer-Policy: strict-origin-when-cross-origin.

## 8. Limitations
- The lab currently uses HTTP rather than HTTPS.
- Juice Shop has a wildcard backend listener.
- Testing covers selected attack patterns and legitimate requests,
  not every possible payload or application feature.
- The environment is intended for controlled educational testing,
  not direct production deployment.

## 9. Intended use
All security testing is restricted to the isolated lab environment
and applications owned or controlled by the project operator.
