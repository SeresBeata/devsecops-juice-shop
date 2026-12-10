# Project

## The aim of the project

The aim of the project is to create a threat analysis about the official OWASP Juice Shop web application with STRIDE and DREAD threat model, which should be documented to the extent of approximately 10–15 potential threats.
In addition, the web application should be checked for security issues using a SAST (Static Application Security Testing) tool.

## Steps of the project

1. Fork and clone OWASP Juice Shop
2. Record the application version and Git commit
3. Identify the application architecture
4. Explore the application features
5. Document 10-15 STRIDE/DREAD threats
6. Perform SAST
7. Perform dependecy analysis

## Fork the original repository, clone personal fork using GitHub Desktop and record

Application: OWASP Juice Shop
Application version: 20.5.0
Original repository: github.com/juice-shop/juice-shop
Project repository: github.com/SeresBeata/devsecops-juice-shop
Version control system: Git
Git client: GitHub Desktop
Development environment: Local computer
Baseline tag: baseline-v20.5.0
Baseline commit SHA: bbcf269708853b5b0456566e66f812e9104117cc
Baseline commit message: 📸 Update bundle analysis screenshot
Baseline commit signed-off-by: GitHub Action

## Architecture of OWASP Juice Shop

OWASP Juice Shop is web application implemented in JavaScript and TypeScript.
It has a three-layer client-server architecture:

- Client Tier: Angular, Angular Material
- Server Tier: Node.js, Express.js
- Storage Tier: SQLite (SQL), MarsDB (NoSQL), File system

## Threat Analysis

These records are to be interpreted based on the STRIDE-annotated-DFD diagram (security\STRIDE-annotated-DFD.mmd).

### Threat records

#### STRIDE category

##### S - Spoofing

1. Threat ID: S01
   Administrator impersonation through SQL injection
   Primary affected elements: P2, E2
   OWASP Top 10 - 2025: A05, A07
   DREAD 9.6

2. Threat ID: S02
   Authentication token forgery
   Primary affected elements: P2
   OWASP Top 10 - 2025: A07
   DREAD 8.6

##### T - Tampering

3. Threat ID: T01
   Unauthorized basket manipulation
   Primary affected elements: P2, D2
   OWASP Top 10 - 2025: A01
   DREAD 7.8

4. Threat ID: T02
   Unauthorized product review modification
   Primary affected elements: P2, D3
   OWASP Top 10 - 2025: A05
   DREAD 7.4

##### R - Repudiation

5. Threat ID: R01
   Denial of a performed transaction
   Primary affected elements: E1, P2
   OWASP Top 10 - 2025: A09
   DREAD 6.0

6. Threat ID: R02
   Concealment of activities through audit log manipulation
   Repudiation (primary), Tampering (secondary)
   Primary affected elements: D4
   OWASP Top 10 - 2025: A09
   DREAD 6.6

##### I - Information disclosure

7. Threat ID: I01
   Unauthorized relational database disclosure
   Primary affected elements: P2, D2
   OWASP Top 10 - 2025: A05
   DREAD 9.4

8. Threat ID: I02
   Unauthorized access to confidential files
   Primary affected elements: P2, D4
   OWASP Top 10 - 2025: A01
   DREAD 8.0

9. Threat ID: I03
   Unauthorized NoSQL data disclosure
   Primary affected elements: P2, D3
   OWASP Top 10 - 2025: A05
   DREAD 8.4

10. Threat ID: I04
    Disclosure of browser-side authentication data
    Primary affected elements: P1, D1, F4
    OWASP Top 10 - 2025: A05
    DREAD 7.6

##### D - Denial of service

11. Threat ID: D01
    NoSQL resource exhaustion
    Primary affected elements: P2, D3
    OWASP Top 10 - 2025: A05
    DREAD 8.8

12. Threat ID: D02
    Application resource exhaustion through API requests
    Primary affected elements: P2, F5
    OWASP Top 10 - 2025: A06, (potentially A10)
    DREAD 8.0

##### E - Elevation of privilege

13. Threat ID: E01
    Vertical privilege escalation
    Primary affected elements: P2
    OWASP Top 10 - 2025: A01
    DREAD 9.2

14. Threat ID: E02
    Horizontal authorization bypass
    Related threat records: T01
    Primary affected elements: P2
    OWASP Top 10 - 2025: A01
    DREAD 8.0

## References

- https://owasp.org/projects/juice-shop
- https://pwning.owasp-juice.shop/companion-guide/latest/introduction/architecture.html
- https://top10.owasp.org/2025/
- https://www.ibm.com/de-de/think/topics/devsecops
- https://digital.ai/de/learn/devsecops-periodic-table/
- https://learn.microsoft.com/de-de/azure/security/develop/threat-modeling-tool-threats#stride-model
- https://learn.microsoft.com/de-de/windows-hardware/drivers/driversecurity/threat-modeling-for-drivers#the-dread-approach-to-threat-assessment
- https://www.threatdragon.com/#/
- https://www.vulnsy.com/blog/dread-risk-assessment-model
- https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
