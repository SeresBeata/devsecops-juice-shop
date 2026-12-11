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

The architectur can be interpreted based on communication-paths-diagram.mmd (security\communication-paths-diagram.mmd).

## Threat Analysis

These records are to be interpreted based on the STRIDE-annotated-DFD diagram (security\STRIDE-annotated-DFD.mmd).

### Threat records

#### STRIDE category

##### S - Spoofing

1. Threat ID: S01
   Summary: Administrator impersonation through SQL injection
   Threat scenario: An attacker bypasses authentication through SQL injection and impersonates an administrator.
   Primary affected elements: P2, E2
   OWASP Top 10 - 2025: A05, A07
   DREAD 9.6
   Calculation: (10 + 10 + 9 + 9 + 10) / 5

2. Threat ID: S02
   Summary: Authentication token forgery
   Threat scenario: An attacker impersonates another identity by submitting a forged authentication token that the server accepts.
   Primary affected elements: P2
   OWASP Top 10 - 2025: A07
   DREAD 8.6
   Calculation: (9 + 9 + 7 + 8 + 10) / 5

##### T - Tampering

3. Threat ID: T01
   Summary: Unauthorized basket manipulation
   Threat scenario: A customer modifies another customer's shopping basket without permission.
   Primary affected elements: P2, D2
   OWASP Top 10 - 2025: A01
   DREAD 7.8
   Calculation: (6 + 9 + 8 + 6 + 10) / 5

4. Threat ID: T02
   Summary: Unauthorized product review modification
   Threat scenario: An attacker modifies product reviews without authorization through NoSQL injection.
   Primary affected elements: P2, D3
   OWASP Top 10 - 2025: A05
   DREAD 7.4
   Calculation: (5 + 9 + 7 + 6 + 10) / 5

##### R - Repudiation

5. Threat ID: R01
   Summary: Denial of a performed transaction
   Threat scenario: A customer denies performing a transaction, and the application cannot provide sufficient audit evidence to establish responsibility
   Primary affected elements: E1, P2
   OWASP Top 10 - 2025: A09
   DREAD 6.0
   Calculation: (5 + 6 + 6 + 3 + 10) / 5

6. Threat ID: R02
   Summary: Concealment of activities through audit log manipulation
   Threat scenario: An attacker modifies or deletes audit records to conceal previous actions and prevent reliable attribution.
   Repudiation (primary), Tampering (secondary)
   Primary affected elements: D4
   OWASP Top 10 - 2025: A09
   DREAD 6.6
   Calculation: (8 + 6 + 3 + 6 + 10) / 5

##### I - Information disclosure

7. Threat ID: I01
   Summary: Unauthorized relational database disclosure
   Threat scenario: An attacker obtains confidential database information through SQL injection.
   Primary affected elements: P2, D2
   OWASP Top 10 - 2025: A05
   DREAD 9.4
   Calculation: (10 + 9 + 8 + 10 + 10) / 5

8. Threat ID: I02
   Summary: Unauthorized access to confidential files
   Threat scenario: An unauthorized party accesses confidential documents or backup files through application file-serving functionality.
   Primary affected elements: P2, D4
   OWASP Top 10 - 2025: A01
   DREAD 8.0
   Calculation: (6 + 10 + 9 + 5 + 10) / 5

9. Threat ID: I03
   Summary: Unauthorized NoSQL data disclosure
   Threat scenario: An attacker obtains other customers' order information through NoSQL injection.
   Primary affected elements: P2, D3
   OWASP Top 10 - 2025: A05
   DREAD 8.4
   Calculation: (8 + 9 + 7 + 8 + 10) / 5

10. Threat ID: I04
    Summary: Disclosure of browser-side authentication data
    Threat scenario: Malicious JavaScript executes within the application's browser context and exposes authentication tokens or sensitive client-side information.
    Primary affected elements: P1, D1, F4
    OWASP Top 10 - 2025: A05
    DREAD 7.6
    Calculation: (9 + 7 + 6 + 6 + 10) / 5

##### D - Denial of service

11. Threat ID: D01
    Summary: NoSQL resource exhaustion
    Threat scenario: An attacker causes expensive or blocking NoSQL operations that degrade application availability.
    Primary affected elements: P2, D3
    OWASP Top 10 - 2025: A05
    DREAD 8.8
    Calculation: (8 + 9 + 7 + 10 + 10) / 5

12. Threat ID: D02
    Summary: Application resource exhaustion through API requests
    Threat scenario: Excessive or resource-intensive API requests exhaust application resources and prevent legitimate users from accessing the service.
    Primary affected elements: P2, F5
    OWASP Top 10 - 2025: A06, (potentially A10)
    DREAD 8.0
    Calculation: (8 + 6 + 6 + 10 + 10) / 5

##### E - Elevation of privilege

13. Threat ID: E01
    Summary: Vertical privilege escalation
    Threat scenario: A normal customer gains access to administrative functionality without possessing the required administrative permissions.
    Primary affected elements: P2
    OWASP Top 10 - 2025: A01
    DREAD 9.2
    Calculation: (10 + 9 + 8 + 9 + 10) / 5

14. Threat ID: E02
    Summary: Horizontal authorization bypass
    Threat scenario: A customer exceeds their assigned permissions by accessing resources belonging to another customer.
    Related threat records: T01
    Primary affected elements: P2
    OWASP Top 10 - 2025: A01
    DREAD 8.0
    Calculation: (7 + 9 + 8 + 6 + 10) / 5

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
