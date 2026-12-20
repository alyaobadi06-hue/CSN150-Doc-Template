# CSN 150 Wazuh — Troubleshooting Log

**Student:** Alya Obadi  
**Course:** CSN 150

Only record issues that actually occurred during deployment and testing.

| Date | Issue observed | What I checked / changed | Actual result |
| --- | --- | --- | --- |
| `2026-12-19` | Dashboard and agent screenshots showed mismatched states (Overview showed `0` registered agents, Endpoints showed `3` active agents on `v4.13.0`, and installer output showed `4.14.3`) | Checked screenshot timestamps, displayed versions, and active views | Identified which screenshots need to be re-captured from the single final deployment before submission |

## Common Diagnostic Areas
- **Dashboard unavailable:** Verify that the cloud server is running, the address is correct, and the firewall permits intended dashboard access from an authorized source.
- **Agent not listed:** Review the generated enrollment instructions, agent service state, manager address, and network reachability.
- **Agent disconnected:** Review the local agent log and service status, then compare the configured manager address and firewall rules.
- **Resource constraints:** Compare actual CPU, memory, and storage with the current official Wazuh requirements.

## Notes
Do not include passwords, enrollment tokens, private keys, or unredacted account details in this document.
```[cite: 1, 2, 3, 4, 6]

If you ran into any other real issue during SSH, firewall rules, `wazuh-install.sh`, or agent enrollment, add a row for it in that same table (or replace the row above if you did not hit that screenshot mismatch).
