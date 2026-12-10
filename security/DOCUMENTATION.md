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

