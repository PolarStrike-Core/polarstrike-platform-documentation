---
description: "Find the cause when a Node or an Indexer does not enroll, does not connect, or reports degraded health after enrollment."
tags: [Platform, Troubleshooting, Enrollment, Nodes, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-12-11"
---

# Troubleshoot enrollment

Find the state or message the Add Node or Add Indexer sheet shows, or the symptom on the Nodes list, then follow the fix. See [How enrollment works](../concepts/how-enrollment-works.md) for the sequence.

| You want to | Read |
| --- | --- |
| Get the sheet to create a token | [Before the sheet creates a token](#before-the-sheet-creates-a-token) |
| Know what the sheet waits for | [While the sheet waits](#while-the-sheet-waits) |
| Recover an enrollment that stopped | [Enrollment needs attention](#enrollment-needs-attention) |
| Fix a Node that enrolled but is not healthy | [After enrollment](#after-enrollment) |

## Before the sheet creates a token

| You see | Why | What to do |
| --- | --- | --- |
| **No published policy with Node roles** | No active Node Policy has published roles of products the License covers. | Create and publish one. See [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md). |
| "active policies are not listed" | A policy is listed only when its roles are published and each role's product is licensed. | Publish the roles, or license the product. |
| **No Node package is published**, or **No Indexer package is published** | No verified installer is published on the Control Plane. | Publish one. See [Publish installers](../infrastructure/publish-installers.md). |
| "You have read-only access to nodes." | You lack the permission to manage Nodes. | Ask for a role that grants it. See [Permissions](../reference/permissions.md). |
| **Token issuance was not confirmed.** | The request for the token did not come back. | Check **Install Tokens** for a new token, then select **Retry issuance**. |
| "A token for many hosts enrolls at least two Nodes." | **Many hosts** needs a count of two or more. | Enter the number of hosts, or choose **One host**. |
| "Enter one address or CIDR range per line, such as 10.20.0.0/16." | An entry in **Allowed networks** is not an address or a range. | Fix or remove the entry. |

## While the sheet waits

| You see | Why | What to do |
| --- | --- | --- |
| "Waiting for the host to use this enrollment token." | The join command has not reached the Control Plane yet. | Check that the command ran, and that the host reaches the address the sheet names. |
| "Identity issued. Waiting for this component's authenticated heartbeat." | The host enrolled but has not yet connected with its new identity. | Check the service on the host and its route to the Control Plane. |
| "The enrollment outcome is not yet confirmed." | The Control Plane cannot yet confirm whether it issued an identity. | Keep the first installation attempt. Do not start another until the status settles. |
| "3 admitted hosts are still finishing." under the count of Nodes enrolled | A **Many hosts** token is in use. Hosts that took a use and have not finished keep retrying with the same token. | Nothing, while the count grows. A host that never finishes needs its service and its route to the Control Plane checked. |
| "A host was refused:" followed by the reason | The Control Plane refused one host, for example because the License's Node limit is reached. Other hosts can still enroll. | Follow the reason, for example extend the License, then run the command on that host again. |

## Enrollment needs attention

<figure><picture><source srcset="../.gitbook/assets/platform-ops-enrollment-attention-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-enrollment-attention.webp" alt="The Add Node sheet showing Enrollment needs attention because the token expired before the host used it, with the New token button"></picture><figcaption><p>Enrollment needs attention</p></figcaption></figure>

The sheet stops waiting when the enrollment can no longer finish by itself.

1. **Enrollment needs attention**: the reason, under the heading. The table below lists each one.
2. **New token**: creates a new token and a new join command when the old token can no longer be used. Run the new command on the host.

| You see | Why | What to do |
| --- | --- | --- |
| The token expired without an issued identity | The host did not use the token within its hour. | Select **New token** and run the new command. |
| The token was revoked without an issued identity | Someone revoked the token on **Install Tokens**. | Select **New token** and run the new command. |
| The Control Plane refused the host, with the reason and the fix | For example, the License's limit of Nodes or Indexers is reached. | Follow the fix the sheet shows, then select **New token**. |
| "More than one identity is linked to this token." | A one-host token was used more than once. | Review the token's enrollment history on **Install Tokens**. |
| "This token expired." or "This token was revoked." with the enrolled count | A **Many hosts** token ended before every host enrolled. | Select **New token** and deploy it to the hosts that are missing. |
| "The issued identity is no longer active." | The identity was revoked after enrollment. | Review the Node, then enroll the host again with a new token. |
| The host's install says the token is not valid, or enrollment is refused | The token is wrong, expired, revoked or used up, or the host enrolls from outside the token's **Allowed networks**. The host is not told which, so a stray host learns nothing about the token. | Check the host's address against the networks you set for the token, then run the same command again: the host retries its attempt. Or start a new enrollment from the sheet and run the new command: the host replaces the refused attempt. |
| The host's install says an unanswered enrollment attempt is saved for another token | An earlier run reached the Control Plane, but its answer never came back. The host keeps that attempt, because the Control Plane may already have issued its identity. | Run the earlier command again. It finishes the enrollment, or the Control Plane refuses it and the new command then works. |

## After enrollment

| You see | Why | What to do |
| --- | --- | --- |
| Status **Offline** | The Control Plane has had no heartbeat from the Node for several intervals. | Check the host and its route to the Control Plane. |
| Health **Degraded** | A configuration error or drift, a part of the policy that failed, or a certificate that expired or is overdue for renewal. | Open the Node's page and read its **Health** and **Configuration**, and **Identity & certificate** under **Operations**. See [Manage a Node](../infrastructure/manage-a-node.md). |
| **Policy application** reads **Awaiting policy** | The Node has not loaded every part of its policy yet. | Select **Reload config** in the Node's **Operations** section. |
| A **Node health** banner above the list | Nodes are offline, degraded, of unknown health, drifted, or have certificate problems. | Sort the list by **Health** to find them, then open each one. |
| The Node's identity is revoked | Its access was revoked. | Enroll the host again with a new token. |

## Next steps

- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Deploy Nodes at scale](../infrastructure/deploy-nodes-at-scale.md)
- [Enroll an Indexer](../infrastructure/enroll-an-indexer.md)
- [Manage install and uninstall tokens](../infrastructure/manage-tokens.md)
