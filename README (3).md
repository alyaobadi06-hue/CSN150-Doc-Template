# Wazuh: Cloud-Based Security Monitoring and Intrusion Detection System

- **Course:** CSN 150
- **Student:** Alya Obadi
- **Professor:** Edwin Reed-Sanchez
- **Status:** In Progress — complete final verification of the DigitalOcean server details and screenshots before submission.

## Project Overview
This project deploys Wazuh on an Ubuntu cloud server hosted on DigitalOcean and connects an authorized endpoint using a Wazuh agent. The Wazuh dashboard is used to review endpoint status, security events, and alerts in a centralized interface.

## Cybersecurity Purpose
Centralized monitoring helps administrators review endpoint telemetry in one place. Wazuh supports event analysis, endpoint visibility, and investigation of potential security issues.

## Architecture
`Monitored endpoint` → `Wazuh agent` → `Wazuh manager` → `Wazuh indexer` → `Wazuh dashboard`

See `wazuh_architecture_diagram.png` for the illustrative architecture diagram.

## Environment
- **Cloud provider:** DigitalOcean
- **Server OS:** Ubuntu `[fill in exact version, e.g., from lsb_release -a]`
- **Wazuh version:** `4.14.3` (from installation output)
- **Endpoint OS:** `[fill in your authorized endpoint OS]`
- **Server resources:** `[fill in actual vCPU / RAM / storage]`
- **Deployment date:** `2026-12-19`

## Step-by-Step Installation & Configuration
1. Create an Ubuntu cloud server on DigitalOcean that meets official Wazuh hardware requirements.
2. Configure a restrictive cloud firewall allowing required SSH, dashboard (`443`), and agent traffic only from authorized sources.
3. Connect to the server using SSH.
4. Update the operating system packages.
5. Install Wazuh using the Quickstart assistant:
   ```bash
   curl -sO [https://packages.wazuh.com/4.14/wazuh-install.sh](https://packages.wazuh.com/4.14/wazuh-install.sh) && sudo bash ./wazuh-install.sh -a

   Testing and Results
Wazuh services:All core services (wazuh-manager, wazuh-indexer, wazuh-dashboard) are active (running).

Agent name / ID: 1 authorized test endpoint (name and ID redacted)

Agent status: active

Events reviewed: 226,415 total events observed in the Security events dashboard view (39,232 authentication failures, 51 authentication successes) on Dec 19, 2026 [confirm these are from your final instance].

Alerts observed: 49 Level 12+ alerts displayed in the Security events view, including sample rules 255563 (level 10), 5710 (level 5), and 30306 (level 5) [confirm these are from your final instance].

FIM test: [Not configured / Configured and actual result]

Troubleshooting
See troubleshooting.md for actual issues encountered and resolved during deployment.

Evidence (screenshots/)
Include genuine, redacted screenshots in screenshots/:

Cloud server overview (DigitalOcean)

Ubuntu version and resource information

Wazuh service status

Wazuh dashboard landing page

Agent summary showing actual connection status

Real event or alert displayed in the dashboard

Security Note: Never upload passwords, enrollment tokens, private keys, or unredacted IP addresses.

References
Wazuh Quickstart: https://documentation.wazuh.com/current/quickstart.html

Wazuh getting started: https://documentation.wazuh.com/current/getting-started/

Wazuh agent installation: https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html

Agent enrollment requirements: https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/requirements.html

Agent enrollment troubleshooting: https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/troubleshooting.html
