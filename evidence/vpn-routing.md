
# Container VPN Routing

**Test Date:** December 25, 2026  
**Status:** Operational  
**Validation Result:** Passed

## Overview

Implemented a containerized VPN gateway using Gluetun
and ProtonVPN to provide encrypted network connectivity
for designated Docker applications.

## Technologies Used

- Docker
- Gluetun
- ProtonVPN
- Linux network namespaces
- systemd

## Implementation

- Deployed Gluetun as a containerized VPN gateway.
- Configured ProtonVPN connectivity.
- Configured application-level network namespace sharing.
- Implemented automated VPN health monitoring.
- Verified VPN container health.

## Validation Commands

### VPN Gateway Health

```bash
sudo docker inspect \
  -f '{{.State.Health.Status}}' gluetun
```

### Network Namespace Verification

```bash
MODE=$(sudo docker inspect \
  -f '{{.HostConfig.NetworkMode}}' qbittorrent)

if [ "$(sudo docker inspect -f '{{.Id}}' "${MODE#container:}")" = \
     "$(sudo docker inspect -f '{{.Id}}' gluetun)" ]; then
    echo "PASS: Application shares Gluetun network"
else
    echo "FAIL: Network mismatch"
fi
```

## Validation Results

| Test | Result |
|---|---|
| Gluetun container health | Healthy |
| Application network namespace | Passed |
| Network configuration match | Confirmed |

## Supporting Evidence

![DNS and VPN Validation](../screenshots/dns-vpn-validation-2026-12-25.png)

## Limitations

These tests confirm VPN gateway health and network namespace
configuration. Additional external egress and traffic leak
testing is required to independently validate VPN routing
and fail-closed behavior.

## Skills Demonstrated

- Docker network administration
- VPN configuration
- Container network namespaces
- Network infrastructure security
- Linux service monitoring
- Network configuration validation
