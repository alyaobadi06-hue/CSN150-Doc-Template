# Wazuh: Cloud-Based Security Monitoring and Intrusion Detection System

**Course:** CSN 150  
**Student:** Alya Obadi  
**Professor:** Edwin Reed-Sanchez

> **Project status:** This repository is a prepared project template. Replace every bracketed placeholder with verified results. Do not claim that deployment, agent enrollment, testing, or screenshots are complete until you have performed those steps.

## Project Overview
This project is designed to deploy Wazuh on an Ubuntu cloud server and connect one authorized endpoint using a Wazuh agent. The Wazuh dashboard is used to review endpoint status, security events, and alerts.

## Cybersecurity Purpose
Centralized monitoring helps administrators review endpoint telemetry in one place. Wazuh can support event analysis, endpoint visibility, and investigation of potential security issues.

## Architecture
Monitored endpoint → Wazuh agent → Wazuh manager → Wazuh indexer → Wazuh dashboard.

See `wazuh_architecture_diagram.png` for an illustrative architecture diagram. It is not proof of a completed deployment.

## Environment
- Cloud provider: DigitalOcean
- Server OS: [actual Ubuntu version]
- Wazuh version: [actual installed version]
- Endpoint OS: [actual endpoint OS]
- Server resources: [actual vCPU / RAM / storage]
- Deployment date: [actual date]

## Implementation Record
1. Create an Ubuntu cloud server that meets the current official Wazuh requirements.
2. Configure a restrictive cloud firewall.
3. Connect to the server using SSH.
4. Update the operating system.
5. Install Wazuh using the current official Quickstart instructions.
6. Open the dashboard and store credentials securely.
7. Generate endpoint deployment instructions from the Wazuh dashboard.
8. Install and enroll an endpoint you own or are authorized to monitor.
9. Verify the endpoint's actual status.
10. Review and document events that genuinely appear in the dashboard.

## Testing and Results
- Wazuh services: [actual observed status]
- Agent name / ID: [do not include sensitive identifiers]
- Agent status: [actual status]
- Events reviewed: [describe actual events]
- Alerts observed: [describe only alerts actually displayed]
- FIM test: [not configured / configured and actual result]

## Troubleshooting
Record only problems that actually occurred. Use `docs/troubleshooting.md`.

## Evidence
Place genuine, redacted screenshots in `screenshots/`. Suggested evidence:
- Cloud server overview
- Ubuntu version and resource information
- Wazuh service status
- Wazuh dashboard landing page
- Agent summary showing actual connection status
- A real event or alert, if available

Never upload passwords, enrollment tokens, private keys, or other secrets.

## References
- Wazuh Quickstart: https://documentation.wazuh.com/current/quickstart.html
- Wazuh getting started: https://documentation.wazuh.com/current/getting-started/
- Wazuh agent installation: https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html
- Agent enrollment requirements: https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/requirements.html
- Agent enrollment troubleshooting: https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/troubleshooting.html
