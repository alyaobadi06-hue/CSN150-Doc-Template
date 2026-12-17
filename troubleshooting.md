# CSN 150 Wazuh — Troubleshooting Log

**Student:** Alya Obadi  
**Course:** CSN 150

Complete this log during the real implementation. Do not list an issue unless it actually occurred.

| Date | Issue observed | What I checked / changed | Actual result |
|---|---|---|---|
| [date] | [actual issue] | [checks performed] | [verified outcome] |
| [date] | [actual issue] | [checks performed] | [verified outcome] |
| [date] | [actual issue] | [checks performed] | [verified outcome] |

## Common diagnostic areas
- **Dashboard unavailable:** verify that the cloud server is running, the address is correct, and the firewall permits intended dashboard access from an authorized source.
- **Agent not listed:** review the generated enrollment instructions, agent service state, manager address, and network reachability.
- **Agent disconnected:** review the local agent log and service status, then compare the configured manager address and firewall rules.
- **Resource constraints:** compare actual CPU, memory, and storage with the current official Wazuh requirements.

## Notes
Do not include passwords, enrollment tokens, private keys, or unredacted account details in this document.
