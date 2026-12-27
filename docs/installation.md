# Installation and Deployment Guide

## 1. Scope

This guide documents the deployment architecture and installation
sequence used by the WAF homelab.

The repository contains configuration snapshots. It is not a
fully automated installation package. Review configuration files
and adapt interface addresses and paths before applying them.

## 2. Prerequisites

- Parrot OS host with KVM/QEMU and virt-manager.
- Kali Linux attacker VM.
- Ubuntu Server defender VM.
- An isolated libvirt network named waf-lab.
- Administrative access to the Ubuntu defender.

## 3. Network preparation

Create or verify the isolated network:

- Network: 10.77.0.0/24
- Host bridge: virbr1
- Host address: 10.77.0.1
- Kali: 10.77.0.10
- Ubuntu: 10.77.0.20

Verify connectivity between the two virtual machines.

Ensure the lab interfaces do not replace the NAT default routes.

## 4. Defender software

The Ubuntu defender uses:

- NGINX
- ModSecurity v3
- ModSecurity NGINX connector
- OWASP CRS 3.3.8
- OWASP Juice Shop
- Apache, MariaDB and DVWA

The recorded package versions are available in
`environment-extracted.txt` and `environment.md` in the `docs/` directory.

## 5. NGINX and ModSecurity

The deployment uses the ModSecurity NGINX connector.

The relevant configuration snapshots are:

- configs/nginx/waf-lab-isolated.conf
- configs/nginx/global-settings.txt
- configs/modsecurity/modsecurity.conf.snapshot (reference snapshot, not the active lab configuration)
- configs/modsecurity/modsecurity-waf-lab.conf

The isolated virtual hosts listen on 10.77.0.20:80.
The isolated snapshot also closes connections with unrecognized Host
headers on `10.77.0.20:80` using NGINX's non-standard 444 code; it does
not describe the behavior of the separate NAT listener.

The existing NAT virtual host and loopback default site were preserved
during deployment, but their configurations are not included here.

## 6. OWASP CRS

The lab loads OWASP CRS 3.3.8 through the ModSecurity
configuration used by the isolated virtual hosts.

The recorded configuration includes:

- CRS setup configuration.
- Request exclusions before CRS.
- CRS rule files.
- Response exclusions after CRS.

The captured NGINX configuration test output dated 2026-12-26 reported
1,855 locally loaded rules. It predates the default-server addition in
the current isolated NGINX snapshot; validate the updated configuration
before deployment.

## 7. Application integration

Juice Shop runs as a systemd service from:

/opt/juice-shop

Its backend port is 3000.

DVWA is installed at:

/var/www/dvwa

Apache serves DVWA on:

127.0.0.1:8081

NGINX forwards requests to the respective application backends.

## 8. Firewall configuration

UFW is active on Ubuntu.

The default incoming policy is deny.

The isolated WAF exception permits TCP port 80 from:

10.77.0.10

to:

10.77.0.20

The recorded firewall rules also permit TCP port 80 from Kali's NAT
address (192.168.122.66) to Ubuntu's NAT address (192.168.122.110).
The NAT virtual-host configuration is not included, so the service
available through that path is unverified.

See configs/firewall/ for the recorded firewall snapshots.

## 9. Hostname resolution

The Kali attacker resolves:

juice.waf-lab.test
dvwa.waf-lab.test

to:

10.77.0.20

The recorded Kali hosts-file entry is:

10.77.0.20 juice.waf-lab.test dvwa.waf-lab.test

## 10. Validation

Before considering a deployment operational:

1. Validate NGINX configuration.
2. Verify systemd service health.
3. Verify network connectivity.
4. Verify both application endpoints.
5. Confirm ModSecurity is enabled.
6. Confirm CRS is loaded.
7. Test legitimate requests.
8. Test representative attack patterns.
9. Inspect ModSecurity audit events.
10. Verify firewall restrictions.

## 11. Important deployment warning

Do not blindly overwrite the existing NGINX configuration
with the isolated virtual-host snapshot.

The lab was deployed alongside an existing NAT virtual host
and loopback default site. Preserve those distinctions.
Those additional virtual-host configurations are not included in this
repository's snapshots.

The Juice Shop wildcard listener on port 3000 is documented
as a defence-in-depth limitation.
