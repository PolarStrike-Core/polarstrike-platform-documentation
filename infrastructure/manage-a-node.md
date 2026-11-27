---
description: "Read a Node's health and configuration, change its policy or roles, run service commands, and disable, revoke or remove it."
tags: [Platform, Infrastructure, Nodes]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage a Node

**Infrastructure** > **Nodes** lists every enrolled Node of the realm. Selecting a row opens the Node detail page, which holds its live readout and every lifecycle action.

## Before you begin

- `nodes:read` to view Nodes, and `nodes:manage` to change or revoke one. Updating a Node needs `updates:manage`. See [Permissions](../reference/permissions.md).
- An enrolled Node. See [Enroll a Node](enroll-a-node.md).

## Read the Nodes list

| Column | Shows |
| --- | --- |
| **Roles** | The roles the Node runs, such as `collector` or `gateway` |
| **Node policy** | The source of the policy (**OWN**, **GROUP**, **TENANT DEFAULT** or **BUILT-IN**), its name and revision |
| **Policy application** | **Reported applied**, **Awaiting policy**, **Degraded**, **Last known**, **Recovered** or **Not reported** |
| **Health** | `healthy`, `degraded` or `unknown` for an online Node, otherwise its status |
| **Reported config state** | `synced`, `pending`, `drifted`, `restart-required`, `error` or `unknown` |
| **Status** | Online, Degraded, Offline, Unknown, Enrolling, Disabled or Revoked |
| **Last heartbeat** | The time of the last heartbeat, or **Never** |

A Node is offline when its last heartbeat is older than 90 seconds or three heartbeat intervals, whichever is longer. Health turns `degraded` when the Node reports a configuration error, drift or an `error` configuration state, a degraded policy consumer, or an expired or overdue certificate.

## Change the policy or roles

On the detail page, open **Configuration**:

- **Assign policy** opens **Node policy assignment**. Choose a policy, or **Inherit from group**. Only published, active policy configuration is applied.
- **Policy source** shows where the policy resolves from: **Own policy (assigned directly to this node)**, **Inherited from node group**, **Inherited from the default group** or **Built-in defaults (no policy resolved)**.
- **Node placement** holds host-specific values: bind addresses, the default Telemetry Indexer, the buffer path and the static engine endpoint.

To change roles, open **Actions** > **Edit roles**. Role changes need a Node restart, and a Node keeps at least one role.

## Run actions

The **Actions** menu holds **Rename**, **Edit roles**, **Service commands**, **Update…**, **View audit in Discover**, **Disable** or **Enable**, **Revoke access** and **Revoke and remove**.

| Action | Effect |
| --- | --- |
| **Reload config** | Asks the Node to fetch and apply its policy now. |
| **Service commands** | Shows copy-only host commands, for example `sudo systemctl restart polarstrike-node` on Linux. |
| **Collect diagnostics**, **Drain**, **Restart service** | Remote commands under **Operations** > **Power & remote control**, tracked in the command history. |
| **Rotate identity** | Queues a new identity certificate for the Node. |
| **Update node** | Requests an exact published release. See [Update Nodes, Indexers and the Control Plane](update-software.md). |
| **Disable** | Ends Control Plane access and excludes the Node from new workload routing. **Enable** restores it. |

## Revoke or remove a Node

- **Revoke access** ends Control Plane access and removes policy and group bindings. The Node record and its history remain. The host is not stopped or uninstalled. Reconnecting needs a new enrollment.
- **Revoke and remove** revokes access, then permanently removes the Node record and its history. Type the Node name to confirm. Unresolved commands or updates block removal.

{% hint style="warning" %}
Neither action uninstalls the host software. Under Tamper Protection, removing the software needs an uninstall token. See [Manage install and uninstall tokens](manage-tokens.md).
{% endhint %}

## Errors

| Code | Meaning |
| --- | --- |
| `PKI_REVOKED_001` | The Node's identity is revoked. It must enroll again. |
| `NODE_CERTIFICATE_001` | The Node's certificate is not valid. |
| `NODE_POLICY_404` | The assigned policy no longer exists. |
| `NODE_CONFIG_SECRET_UNAVAILABLE` | A secret the policy references could not be resolved. |

## Next steps

- [Group Nodes](group-nodes.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
