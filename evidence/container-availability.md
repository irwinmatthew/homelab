
# Container Infrastructure Availability

**Test Date:** December 25, 2026  
**Result:** Passed

## Environment

- Operating System: Debian GNU/Linux 13.8 (Trixie)
- Container Runtime: Docker 29.10.2
- Container Management: Portainer

## Objective

Verify container availability and identify stopped or unhealthy
services within the homelab infrastructure.

## Validation Commands

```bash
cat /etc/os-release
docker --version
sudo docker ps -a --format 'table {{.Names}}\t{{.Status}}'
```

## Recorded Results

| Container | Status | Reported Health |
|---|---|---|
| Homepage | Running | Healthy |
| AdGuard Home | Running | Not reported |
| Uptime Kuma | Running | Healthy |
| qBittorrent | Running | Not reported |
| Gluetun | Running | Healthy |
| Prowlarr | Running | Not reported |
| Sonarr | Running | Not reported |
| Radarr | Running | Not reported |
| Plex | Running | Healthy |
| Seerr | Running | Not reported |
| Portainer | Running | Not reported |

## Findings

- All 11 listed containers were running.
- Four containers reported healthy status.
- No stopped containers were identified.

Container running status alone does not establish full application
functionality. Application-specific health tests provide additional
validation.



## Supporting Evidence

Terminal output captured on December 25, 2026, demonstrating:

- Debian Linux operating system verification.
- Docker version verification.
- Availability of all 11 deployed containers.
- Successful health status for four containers.

![Container Availability Validation](../screenshots/container-availability-2026-12-25.png)

*Image edited for privacy to remove identifying information.
The documented results are based on the original terminal output.*



## Skills Demonstrated

- Linux systems administration
- Docker container management
- Infrastructure monitoring
- Service availability validation
- System diagnostics
