---
description: "Update Nodes, Indexers and the Control Plane to a signed release: one target from its detail page, or many through update policies with rings and approvals."
tags: [Platform, Infrastructure, Updates, Releases]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Update Nodes, Indexers and the Control Plane

**Management** > **Software** holds signed component versions, update policies, approvals and rollout progress. Control Plane updates always go through an approved update policy. Nodes and Indexers can also be updated from their list or detail page.

## Before you begin

- `updates:read` to open **Software**, and `updates:manage` to request updates, create policies and decide approvals. Viewing the release source needs platform `control_plane:read`. See [Permissions](../reference/permissions.md).
- A published, verified release of the component. See [Publish installer artifacts](publish-installers.md).

## Update one or more Nodes or Indexers

1. On **Infrastructure** > **Nodes** or **Infrastructure** > **Indexers**, select the targets and choose **Update…**, or open one target and select **Update…**.
2. In the update sheet, choose the **Release (component · SKU · version · channel)**.
3. Select **Request updates (N)**.

Each target receives its own update job. Acceptance is not completion: follow each job in **Update history** with **View target outcomes**.

To go back to an earlier version, request that version as a new update. On a Node detail page, **Request previous version** does this for a manual update job.

## Create an update policy

1. On **Software**, under **Update policies**, select **New policy**.
2. Enter **Name** and choose **Component**: `node`, `indexer` or `control_plane`.
3. Choose **Channel**: `stable`, `rc`, `beta` or `alpha`, and the **Package component** and **SKU (binary flavor)**.
4. Choose **Mode**: `require-approval`, `auto` or `manual`.
5. Set **Max parallel** and **Failure threshold %**.
6. Define **Rings (JSON: cumulative percent, last must be 100)**. The default is a canary ring of 5 percent with a 60-minute bake, then a broad ring of 100 percent.
7. Optional: set **Selector (JSON)** and **Maintenance window (JSON, optional)**.
8. Save the policy.

Control Plane policies require approval, update one instance at a time and stop on the first failure.

## Approve a rollout

Under **Approvals**, filter **Decision status** by **Pending**. Select **Review rollout**, then **Approve** or **Reject**. Approving a Control Plane update asks you to confirm **Approve Control Plane update to {version}** with **Approve update**.

## Follow and stop a rollout

**Rollouts** lists each rollout with its status: `pending_approval`, `scheduled`, `ring_active`, `baking`, `stopping`, `completed`, `halted` or `failed`. Ring progress shows succeeded, failed and rolled back targets. Select **View targets**, or **View instances** for a Control Plane rollout.

To stop, select **Stop remaining updates** and enter a reason. Remaining dispatch and activation stop. Applied updates are not rolled back.

{% hint style="warning" %}
A Control Plane update runs database migrations that cannot be reversed. Back up the database before you approve it.
{% endhint %}

## Errors

| Code | Meaning |
| --- | --- |
| `UPDATE_PACKAGE_REFUSED` | The target refused the package. |
| `UPDATE_ROLLOUT_STOPPED`, `UPDATE_OPERATION_STOPPED` | The rollout or the operation was stopped. |
| `UPDATE_INVALID_SIGNATURE` | The release signature is not valid. |

## Next steps

- [Publish installer artifacts](publish-installers.md)
- [Add a Control Plane replica](add-a-replica.md)
- [Manage a Node](manage-a-node.md)
