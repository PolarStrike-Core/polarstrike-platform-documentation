---
description: "Find the cause when a Node or an Indexer does not enroll, does not connect, or reports degraded health after enrollment."
tags: [Platform, Troubleshooting, Enrollment, Nodes, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Troubleshoot enrollment

Find the state or message the Add Node or Add Indexer sheet shows, or the symptom on the Nodes list, then follow the fix. See [How enrollment works](../concepts/how-enrollment-works.md) for the sequence.

## Before the sheet issues a token

| Message | Cause | Fix |
| --- | --- | --- |
| **No published policy with Node roles** | No active Node Policy has published roles of licensed products. | Create and publish one. See [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md). |
| "{n} active policies are not listed" | A listed policy needs published Node roles, and each role needs its product licensed. | Publish roles, or license the product. |
| "No {format} published for {os} yet." | No verified release in that format. | Publish one. See [Publish installer artifacts](../infrastructure/publish-installers.md). |
| "You have read-only access to nodes." | You lack `nodes:manage`. | Ask for a role that grants it. |
| **Token issuance was not confirmed.** | The token request did not return. | Select **Retry issuance**, after checking **Install Tokens**. |

## While the sheet waits

| Message | Cause | Fix |
| --- | --- | --- |
| "Waiting for the host to use this enrollment token." | The join command has not reached the Control Plane. | Check that the command ran, and that the host reaches the enrollment URL in the sheet footer. |
| "Identity issued. Waiting for this component's authenticated heartbeat." | The host enrolled but has not connected with its new identity. | Check the host's service and its route to the Control Plane. |
| "The enrollment outcome is not yet confirmed." | The Control Plane cannot confirm whether it issued an identity. | Keep the original installation attempt. Do not start another until the status settles. |
| "Installer changed. Copy a fresh command." | The installer changed after you copied the command. | Copy the command again. |

## Enrollment needs attention

| State or code | Cause | Fix |
| --- | --- | --- |
| Token expired | The token expired without an issued identity. | Select **New token** and run the new command. |
| Token revoked | The token was revoked without an issued identity. | Select **New token**. |
| `LICENSE_CAPACITY_EXHAUSTED` | The license Node or Indexer limit is reached. | Raise the limit or retire a component, then select **New token**. See [Import a license](../administration/import-a-license.md). |
| More than one identity is linked to this token | The token was used more than once. | Review the enrollment history on **Install Tokens**. |
| The issued identity is no longer active | The identity was revoked after enrollment. | Review the Node, then enroll again with a new token. |
| `FORBIDDEN` on the host | The token is invalid, expired or already used. | Start a new enrollment. |
| `NODE_ENROLLMENT_POLICY_MISMATCH` | The enrollment request does not match the token's policy. | Copy a fresh command from the sheet. |
| `NODE_ENROLLMENT_IN_PROGRESS` | Another enrollment with this token is running. | Wait, then refresh the status. |

## After enrollment

| Symptom | Cause | Fix |
| --- | --- | --- |
| Status **Offline** | No heartbeat for 90 seconds or three intervals. | Check the host and its route to the Control Plane. |
| Health `degraded` | A configuration error, drift, a degraded policy consumer, or an expired or overdue certificate. | Open the Node and read **Configuration sync** and **Identity & certificate**. See [Manage a Node](../infrastructure/manage-a-node.md). |
| **Policy application** reads **Awaiting policy** | The Node has not applied the resolved policy. | Select **Reload config** on the Node. |
| Banner **N nodes report degraded health.** | More than two Nodes are degraded. | Select **Review nodes**. |
| `PKI_REVOKED_001` | The identity is revoked. | Enroll the host again with a new token. |

## Related

- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Enroll an Indexer](../infrastructure/enroll-an-indexer.md)
- [Manage install and uninstall tokens](../infrastructure/manage-tokens.md)
