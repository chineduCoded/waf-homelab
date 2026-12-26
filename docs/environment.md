# WAF Homelab Environment

Assessment date: 2026-12-26

## Host

- Operating system: Parrot OS 7.3 Security Edition
- Virtualisation: KVM/QEMU
- Management: virt-manager

## Virtual machines

### Kali Linux — Attacker

- Isolated interface: eth1
- Isolated address: 10.77.0.10/24
- NAT interface: eth0
- NAT address: 192.168.122.66/24

### Ubuntu Server — Defender

- Isolated interface: enp7s0
- Isolated address: 10.77.0.20/24
- NAT interface: enp1s0
- NAT address: 192.168.122.110/24

## Isolated network

- Libvirt network: waf-lab
- Bridge: virbr1
- Host address: 10.77.0.1/24
- Network: 10.77.0.0/24

## Defender software

| Component | Version |
|---|---|
| NGINX | 1.28.3 |
| ModSecurity | 3.0.14 |
| ModSecurity NGINX connector | 1.0.3 |
| OWASP CRS | 3.3.8 |

## Applications

- OWASP Juice Shop: /opt/juice-shop
- DVWA: /var/www/dvwa

## Services

- NGINX: active
- Juice Shop: active
- Apache: active
- MariaDB: active

## Network exposure

- WAF HTTP listener: 10.77.0.20:80
- Juice Shop backend: wildcard listener on port 3000
- DVWA Apache backend: 127.0.0.1:8081
- MariaDB: 127.0.0.1:3306

UFW is active with default-deny incoming policy.
The configured lab exception permits Kali (10.77.0.10)
to access Ubuntu (10.77.0.20) on TCP port 80.

## Notes

The Juice Shop wildcard listener is a known defence-in-depth
limitation. Direct backend connection attempts from Kali timed
out during testing. The firewall policy should be revalidated
after changes to interfaces or firewall rules.
