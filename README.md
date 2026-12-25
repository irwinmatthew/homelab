
# Personal Homelab


## Overview

A personal homelab designed to develop practical experience
in Linux systems administration, networking, cybersecurity,
containerization, infrastructure automation, and data protection.

As a Cybersecurity student at the University of Nebraska at Omaha
and a railroad signal maintainer with experience maintaining
safety-critical infrastructure, I use this environment to expand
my technical knowledge and develop practical IT and cybersecurity
skills.

This repository documents completed projects, infrastructure
design, technical implementations, troubleshooting, and lessons
learned throughout the development of my homelab.


## Technology Stack

| Category | Technologies |
|---|---|
| Operating System | Debian Linux |
| Containerization | Docker, Portainer |
| Remote Administration | SSH, Tailscale, Cockpit |
| Network Security | AdGuard Home, Quad9, Gluetun |
| Monitoring | Uptime Kuma, Glances |
| Automation | Bash, systemd |
| Storage | ext4, SMART |
| Data Protection | Automated backups, SHA-256 |

## Completed Projects

### 1. Linux Server Deployment & Administration

Deployed a Debian 13 Linux server as the foundation of a
self-hosted infrastructure environment.

- Installed and configured the Linux operating system.
- Configured hostname, network connectivity, and system settings.
- Configured SSH for remote command-line administration.
- Deployed Cockpit for web-based system administration.
- Verified system stability and service availability following reboots.

**Skills:** Linux, Bash, SSH, system administration, troubleshooting.

### 2. Secure Remote Access

Implemented secure remote management capabilities without
requiring public-facing administrative ports.

- Configured SSH key-based authentication.
- Disabled password-based SSH authentication.
- Deployed Tailscale for encrypted remote connectivity.
- Verified remote administration from an external network.
- Established remote access to administrative dashboards.

**Skills:** Authentication, VPNs, SSH, access control, networking.

### 3. Containerized Infrastructure

Built a self-hosted application environment using Docker.

- Installed and configured Docker Engine.
- Deployed Portainer for container administration.
- Deployed and configured 10 containerized services.
- Configured persistent application storage.
- Troubleshot container connectivity and service integration.
- Verified automatic container recovery following a system reboot.

**Skills:** Docker, container networking, application deployment,
persistent storage, infrastructure troubleshooting.

### 4. Infrastructure Monitoring

Implemented monitoring solutions to improve visibility into
system performance and service availability.

- Deployed Uptime Kuma for service availability monitoring.
- Configured Glances for host resource monitoring.
- Integrated service status information into a centralized dashboard.
- Monitored CPU, memory, storage, and service availability.
- Implemented automated service health checks.

**Skills:** Infrastructure monitoring, availability management,
system diagnostics, observability.

### 5. Storage Administration

Configured dedicated persistent storage for self-hosted
applications and data.

- Inspected storage devices using Linux diagnostic utilities.
- Performed extended SMART drive health testing.
- Created and formatted an ext4 filesystem.
- Configured persistent filesystem mounting.
- Verified storage availability and filesystem configuration.

**Skills:** Linux filesystems, storage administration, SMART,
disk partitioning, hardware diagnostics.

### 6. Container Network Security

Implemented encrypted VPN routing for selected containerized
applications.

- Deployed Gluetun as a containerized VPN gateway.
- Configured ProtonVPN connectivity.
- Routed selected application traffic through the VPN gateway.
- Troubleshot communication between networked containers.
- Implemented automated VPN health monitoring.

**Skills:** VPN routing, Docker networking, network troubleshooting,
encrypted communications.

### 7. DNS Security & Filtering

Implemented centralized DNS filtering using AdGuard Home.

- Deployed and configured AdGuard Home.
- Configured network-wide DNS filtering.
- Configured encrypted upstream DNS using Quad9.
- Verified legitimate domain resolution.
- Verified blocking of advertising domains.
- Integrated DNS service monitoring into the infrastructure.

**Skills:** DNS administration, encrypted DNS, network security,
DNS filtering, network diagnostics.

### 8. Infrastructure Automation

Implemented automated administrative tasks using Bash
and systemd.

- Configured systemd services and timers.
- Automated recurring infrastructure health checks.
- Implemented VPN connectivity monitoring.
- Implemented DNS availability and filtering checks.
- Scheduled recurring configuration backups.
- Verified automated task execution.

**Skills:** Bash scripting, systemd, Linux automation,
service management, task scheduling.

### 9. Automated Backups & Data Integrity

Implemented an automated configuration backup solution
for homelab infrastructure.

- Created a Bash-based backup process.
- Scheduled nightly configuration backups.
- Implemented automated backup retention policies.
- Configured SHA-256 checksum generation and verification.
- Defined backup inclusion and exclusion rules.
- Verified successful backup execution and archive integrity.
- Confirmed AdGuard Home configuration backup coverage.

**Skills:** Backup administration, data integrity, SHA-256,
automation, Linux storage management.

### 10. Infrastructure Reliability & Recovery

Performed infrastructure testing to verify service reliability
and system recovery behavior.

- Tested server behavior following a system reboot.
- Verified automatic recovery of 10 Docker containers.
- Verified remote administrative access following reboot.
- Validated backup archive integrity.
- Monitored application and host availability.

**Skills:** Infrastructure reliability, recovery validation,
fault isolation, systematic troubleshooting.

### 11. Centralized Infrastructure Dashboard

Configured a centralized dashboard to simplify infrastructure
administration and monitoring.

- Deployed Homepage as a centralized service dashboard.
- Organized access to self-hosted services.
- Integrated service monitoring widgets.
- Configured AdGuard Home statistics integration.
- Implemented protected credential integration for widgets.

**Skills:** Service integration, credential management,
infrastructure monitoring, dashboard administration.



## Future Projects

### Infrastructure
- [ ] 12U server rack installation
- [ ] Managed network switch deployment
- [ ] Patch panel and structured cabling
- [ ] UPS integration
- [ ] Additional server nodes

### Networking & Cybersecurity
- [ ] Firewall administration
- [ ] Network segmentation and VLANs
- [ ] SIEM deployment and security monitoring
- [ ] Network traffic analysis
- [ ] Intrusion detection and prevention

### Automation & Data Protection
- [ ] Off-server backup storage
- [ ] Backup restoration and disaster recovery testing
- [ ] Automated failure notifications
- [ ] Infrastructure automation with Ansible


## Objectives

Develop hands-on technical skills to support a career in
cybersecurity, IT infrastructure, and critical infrastructure
security.

## Status

Active development — December 2026 to Present.

