---
description: "Find a Node, read its health and whether it runs its Node Policy, change its policy or roles, run commands, and disable, revoke or remove it."
tags: [Platform, Infrastructure, Nodes]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Manage a Node

**Infrastructure**, **Nodes** lists every enrolled Node of the tenant. A Node's page shows whether it is healthy and runs its Node Policy, and holds every action you can take on it.

| You want to | Read |
| --- | --- |
| Find a Node and read its state | [Find a Node](#find-a-node) |
| Read one Node's health and identity | [Open a Node's page](#open-a-nodes-page) |
| See which policy it runs, or change it | [Check or change its policy](#check-or-change-its-policy) |
| Rename it, change roles, update, disable or remove it | [Act on a Node](#act-on-a-node) |

## Find a Node

<figure><picture><source srcset="../.gitbook/assets/platform-ops-nodes-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-nodes-list.webp" alt="The Nodes tab listing five Nodes with their roles, host, version, Node Policy, policy application, health, reported config state, status and last heartbeat"></picture><figcaption><p>The Nodes list</p></figcaption></figure>

The **Nodes** tab lists every enrolled Node; the other tabs hold Node Policies, Node Groups and the install and uninstall tokens. **Search nodes** finds a Node by name, host or role.

1. **Status**: shows only Nodes in the states you pick: Online, Degraded, Offline, Unknown, Enrolling, Disabled or Revoked.
2. **Add Node**: enrolls a new host. See [Enroll a Node](enroll-a-node.md).
3. **Node name**: opens the Node's page.
4. **Policy application**: whether the Node reports that it runs its policy. See the table below.
5. **Health**: the Node's health as the Control Plane computed it from the last heartbeat.

Select Nodes with their checkboxes to act on several at once: **Update…**, **Revoke access** or **Revoke and remove**.

When a Node is offline, degraded, of unknown health, drifted from its configuration, or its certificate expired or is overdue for renewal, a **Node health** banner above the list counts them. Sort by **Health** or **Reported config state** to find them.

| Column | What it shows |
| --- | --- |
| **Roles** | The roles the Node runs, such as collector, scanner or gateway. |
| **Host** | The host name the Node reports. |
| **Node policy** | Where its policy comes from, the policy name and its revision. |
| **Policy application** | **Reported applied**: every part of the policy is in use. **Awaiting policy**: a part is not loaded yet. **Recovered**: a part failed and came back. **Degraded**: a part failed to apply. **Last known**: the Node is offline, so this is its last report. **Not reported**: the Node has not reported yet. |
| **Health** | Healthy, degraded or unknown for an online Node, otherwise its status. A certificate that expired or is overdue for renewal adds a badge. |
| **Reported config state** | Whether the Node runs the configuration version it should, such as synced or pending. |
| **Status** | Online, Degraded, Offline, Unknown, Enrolling, Disabled or Revoked. |
| **Last heartbeat** | When the Node last reported. |

A Node is offline when its last heartbeat is older than 90 seconds or three heartbeat intervals, whichever is longer. Its health turns degraded when it reports a configuration error or drift, a part of its policy fails to apply, or its certificate is expired or overdue for renewal.

## Open a Node's page

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-page.webp" alt="A Node's page with its status, the vitals band for health, uptime, configuration, policy and last heartbeat, the section list and the Overview section"></picture><figcaption><p>A Node's page</p></figcaption></figure>

1. **Actions**: every action on this Node. See [Act on a Node](#act-on-a-node).
2. **Health**: the live health of the host and its resources. **Uptime** beside it says how long the Node has run.
3. **Configuration**: whether the Node runs the configuration version its policy sets.
4. **Policy**: the Node Policy it runs and the revision. Select the name to open the policy.
5. **Overview**: the sections of the page. **Overview** shows status, identity, host and roles. **Policy** shows the one policy it runs. **Network** lists its interfaces and where its services listen. **Telemetry** shows its logs and the Indexers it sends Telemetry to. **Security** lists recent Security Events. **Operations** holds its identity, lifecycle, commands and updates. **Diagnostics** shows the install context and host diagnostics. A product role can add its own sections.
6. **Edit**: changes the Node's roles. A Node keeps at least one role.

The band also shows **Last heartbeat**, **Identity events (24h)** and **Posture**, the enforcement state the Node reports.

## Check or change its policy

Open the **Policy** section of the Node's page.

| Row | What it says |
| --- | --- |
| **Policy** | The Node Policy it runs. Select it to open the policy. When none resolves, the built-in defaults apply. |
| **Revision** | The published revision in use. |
| **How it applies** | **Chosen for this node**, **From its node group**, **From the default node group** or **Built-in defaults, no policy**. |
| **On the node** | Whether the Node runs that configuration, for example "Up to date, configuration version 9". **Sync now** asks the Node to fetch its policy now. |

To change it, select **Change policy** (or **Choose a policy** when none is chosen for this Node), and choose a published policy, or let the Node inherit from its group again. Only published policy configuration is applied. Every setting applies while the Node runs, except a new spool location or a new set of roles, which wait for its next restart.

What the policy sets is shown on the policy's own page, never on the Node's. See [Create and publish a Node Policy](publish-a-node-policy.md).

## Act on a Node

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-actions.webp" alt="The Actions menu of a Node: Rename, Edit roles, Service commands, Update, View audit in Discover, Disable, Revoke access and Revoke and remove"></picture><figcaption><p>The Actions menu of a Node</p></figcaption></figure>

1. **Rename**: changes the name shown everywhere.
2. **Edit roles**: changes the roles the Node runs. A new set of roles takes effect when the Node restarts.
3. **Service commands**: shows commands to copy and run on the host yourself: the service status, a service restart and a diagnostics bundle with secrets removed. The Console runs nothing.
4. **Update…**: requests an exact published version for this Node. See [Update Nodes, Indexers and the Control Plane](update-software.md).
5. **View audit in Discover**: opens the audit records of this Node in Atlas Discover.
6. **Disable**: ends the Node's access to the Control Plane and keeps it out of new work. **Enable** gives the access back.
7. **Revoke access**: ends access for good and removes its policy and group bindings. The record and its history stay. The host is not stopped or uninstalled; to connect again it needs a new enrollment.
8. **Revoke and remove**: revokes access, then deletes the record and its history. Type the Node's name to confirm. Unfinished commands or updates block the removal.

Remote commands, such as collecting diagnostics, draining or restarting the service, and rotating the Node's identity, are in the **Operations** section, where each one is tracked in the command history.

{% hint style="warning" %}
No action uninstalls the software from the host. When Tamper Protection is on in the Node Policy, removing the software from the host needs an uninstall token. See [Manage install and uninstall tokens](manage-tokens.md).
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| See Nodes and their pages | `nodes:read` |
| Rename, change roles or policy, run commands, disable, revoke or remove | `nodes:manage` |
| Update a Node | `updates:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Node health** banner with nodes offline | Their heartbeat stopped. | Check that the host runs and reaches the Control Plane. Open the Node for its last report. |
| **Policy application** reads **Degraded** | A part of the policy could not be applied on the Node. | Open the Node's **Policy** section for the part that failed and the reason. Fix the policy and publish it again. |
| **On the node** reads "Could not apply version …" | The Node refused the configuration. It keeps running the last version that worked, shown under **Runs instead**. | Read the **Error** row, correct the policy, and publish it again. |
| A certificate badge in **Health** | The Node's identity certificate expired or is overdue for renewal. | Rotate its identity in **Operations**. If it expired, enroll the Node again. |
| **Revoke and remove** is refused | The Node has commands or updates that have not finished. | Follow them in **Operations** until they finish, then try again. |

## Next steps

- [Group Nodes](group-nodes.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
