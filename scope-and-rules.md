# Scope and Rules of Engagement

## In scope
| ID | Target | Description |
|---|---|---|
| LAB-01 | `127.0.0.1:8080` | Local training web application |
| LAB-02 | `192.168.56.20` | Deliberately vulnerable VM, host-only |

## Out of scope
All other systems, networks, public IPs, production environments, third-party assets, and devices not explicitly listed.

## Restrictions
- No DoS or stress testing.
- No third-party scanning.
- No persistence.
- No outbound traffic from LAB-02.
- No destructive changes or real-user data collection.
- Stop if scope or isolation is uncertain.

Record the authorization owner, test window, assessor workstation, and any changes to scope before testing.
