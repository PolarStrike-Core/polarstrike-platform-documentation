---
description: "Update Nodes, Indexers and the Control Plane to a signed version: one target from its page, or many through an update policy with rings, approvals and a maintenance window."
tags: [Platform, Infrastructure, Updates, Releases]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Update Nodes, Indexers and the Control Plane

**Administration**, **Software** holds the signed versions the Control Plane can install, the update policies that decide when they install, the approvals, and the progress of every rollout. Nodes and Indexers can also be updated one at a time from their own page. The Control Plane is only updated through an approved update policy.

| You want to | Read |
| --- | --- |
| Update a few Nodes or Indexers now | [Update one target or a few](#update-one-target-or-a-few) |
| Update many targets in stages | [Create an update policy](#create-an-update-policy) |
| Let a rollout start, or refuse it | [Approve a rollout](#approve-a-rollout) |
| See how far a rollout got, or stop it | [Follow or stop a rollout](#follow-or-stop-a-rollout) |

## Before you begin

- In a tenant, **Software** manages that tenant's Nodes and Indexers. In Platform administration, choose the tenant under **Tenant** at the top of **Software** first: the policies, approvals, rollouts and update history below it are that tenant's. **Platform space** manages the platform's own installations. See [Realms and scopes](../concepts/realms-and-scopes.md).
- A published, verified package of the version. See [Publish installer artifacts](publish-installers.md).

## Update one target or a few

1. Open **Infrastructure**, **Nodes** or **Infrastructure**, **Indexers**. Select the targets and choose **Update…**, or open one target and choose **Update…** in its actions menu.
2. Under **Release (component | SKU | version | channel)**, choose the exact version to install.
3. Select **Request updates**.

Each target gets its own update job. A job that was accepted is not yet installed: follow it in **Software**, **Update history**, where **View target outcomes** shows each target's result. To go back to an earlier version, request that version the same way.

## Create an update policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-software-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-software-policy.webp" alt="The New update policy sheet with the policy name, what it updates, the channel, the mode and the Create policy button"></picture><figcaption><p>A new update policy</p></figcaption></figure>

Open **Software**, select the **Policies** tab, then **New policy**.

1. **Name**: a name that says which installations it covers, for example `Workstation Nodes`.
2. **Updates of**: **Nodes**, **Indexers** or **Control Planes**. It cannot change after the policy is created.
3. **Channel**: the release channel the policy follows, from the most tested to the newest: stable, rc, beta or alpha. Choose the **Package** and the **SKU**, the build flavor to install, below it.
4. **Mode**: **After an approval**, **By itself**, or **When somebody starts it**. **At the same time, at most** limits how many targets update together, and **Stops at failures (percent)** halts the rollout when that share of targets fails.
5. **Create policy**: saves the policy.

Lower in the sheet:

| Section | What it sets |
| --- | --- |
| **Targets** | Every Node, Indexer or Control Plane, or only chosen Nodes and Node groups. |
| **Rings** | The stages of a rollout. Each ring **Reaches (percent)** of the targets, **Then waits (minutes)** before the next one. The last ring reaches 100 percent. |
| **When** | **Only in a maintenance window**: the days, the time the window **Opens** and **Closes**, and the **Time zone**. When it is off, updates start at any time. |

A Control Plane policy always waits for an approval, updates one instance at a time, and stops at the first failure.

## Approve a rollout

On the **Approvals** tab, set **Decision status** to **Pending**.

1. Select **Review rollout** to see the version, the targets and the rings.
2. Select **Approve** to let the rollout start, or **Reject** to refuse it.

Approving a Control Plane update asks you to confirm with **Approve update**.

{% hint style="warning" %}
A Control Plane update restarts the Control Plane and changes its database in a way that cannot be undone. Back up the database before you approve it.
{% endhint %}

## Follow or stop a rollout

The **Rollouts** tab lists each rollout with its version, status and current ring. Select **View targets** to see each target's result, or **View instances** for a Control Plane rollout.

To stop a rollout, select **Stop remaining updates** and enter a reason. Targets that were not reached are left alone. Targets that already updated keep the new version.

**Update history** lists every update job, from which version to which. **Recovery** and **Package repair** hold the requests to restore or repair an installation, and **Manifests** lists the signed release manifests the Control Plane knows.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Software** | `updates:read` |
| Request updates, create policies, approve or stop a rollout | `updates:manage` |
| See the release source | `control_plane:read` |
| Create a Control Plane policy | `control_plane:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "No versions discovered" | No signed version is known yet. | Publish a package, or let the Control Plane download versions from its release source. See [Publish installer artifacts](publish-installers.md). |
| **Approve** cannot be selected | Someone else must decide, or the approval has no exact plan. The tooltip says which. | Ask another approver, or start a new rollout. |
| "This release has no registered update archive." | The version has no package for that target. | Publish the package for the target's system and architecture. |
| A rollout shows **Halted** | Too many targets failed. | Open **View targets**, fix the failing hosts, then start a new rollout. |
| "Connection paused. Reconnect before submitting requests." | The Console lost its connection to the Control Plane. | Wait until it reconnects, then try again. |

## Next steps

- [Publish installer artifacts](publish-installers.md)
- [Add a Control Plane replica](add-a-replica.md)
- [Manage a Node](manage-a-node.md)
