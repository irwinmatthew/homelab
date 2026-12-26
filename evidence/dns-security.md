
# DNS Security and Filtering

**Test Date:** December 25, 2026  
**Status:** Operational  
**Validation Result:** Passed

## Overview

Implemented centralized DNS filtering using AdGuard Home
to improve network visibility, block unwanted domains,
and provide controlled DNS resolution.

## Technologies Used

- AdGuard Home
- Quad9
- Docker
- DNS
- Linux
- systemd

## Implementation

- Deployed AdGuard Home as a Docker container.
- Configured DNS filtering.
- Configured encrypted upstream DNS using Quad9.
- Implemented automated DNS health and filtering checks.
- Integrated AdGuard Home monitoring into the centralized
  infrastructure dashboard.

## Validation Commands

The internal DNS address is stored in a variable and omitted
from public documentation.

```bash
dig @"$DNS" example.com +noall +comments +answer
dig @"$DNS" ad.doubleclick.net +noall +comments +answer
```

## Validation Results

| Test | Expected Result | Actual Result |
|---|---|---|
| Legitimate domain resolution | Valid IPv4 address | Passed |
| Advertising domain filtering | Blocking response | 0.0.0.0 |
| DNS query response | Successful response | NOERROR |

Both DNS resolution and domain filtering worked as expected
during testing against the configured DNS endpoint.

## Troubleshooting

### Initial Issue

DNS queries directed to localhost returned a
connection-refused error.

### Investigation

Inspected the AdGuard Home container's network configuration
and published DNS port bindings.

### Root Cause

AdGuard Home was bound to the server's LAN interface
rather than the localhost interface.

### Resolution

Directed validation queries to the configured LAN endpoint.

### Outcome

Legitimate DNS resolution and advertising domain filtering
both passed without requiring configuration changes.

## Supporting Evidence

![DNS and VPN Validation](../screenshots/dns-vpn-validation-2026-12-25.png)

## Limitations

These tests verify DNS resolution and filtering at the
configured endpoint. They do not independently verify
encrypted upstream traffic or DNS usage by every network client.

## Skills Demonstrated

- DNS administration
- DNS filtering
- Network security
- Docker networking
- Network troubleshooting
- Service monitoring
- Technical documentation
