# Assessment Methodology

1. **Authorization and isolation:** confirm written permission, target identity, test window, and host-only mode.
2. **Asset inventory:** record host, OS/application versions where observable, address, purpose, and owner.
3. **Discovery:** perform limited, non-destructive checks only against LAB-01 and LAB-02.
4. **Review:** inspect exposed services and application security behavior.
5. **Validation:** safely confirm suspected weaknesses; do not infer a vulnerability from a port or banner alone.
6. **Evidence:** save minimal sanitized logs/screenshots with timestamps and tool versions.
7. **Risk:** score validated findings using CVSS v3.1 and explain the vector.
8. **Classification:** map applicable web findings to the course-required OWASP Top 10 edition.
9. **Remediation:** assign an owner, action, and target date.
10. **Retest:** verify the original condition is resolved and record closure evidence.

Do not attempt exploitation that risks disruption, persistence, data exposure, or leaving the authorized lab boundary.
