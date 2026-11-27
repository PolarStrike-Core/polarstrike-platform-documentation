---
description: "Create an Indexer Policy for Atlas or Forecast Indexers, configure storage, tiers and query limits, and publish it."
tags: [Platform, Infrastructure, Indexers, Indexer Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Publish an Indexer Policy

An Indexer Policy manages Indexer configuration centrally. Indexers fetch their resolved policy and render a managed `polarstrike-indexer.toml`. Each policy belongs to one product, Atlas or Forecast.

## Before you begin

- `indexer_policies:read` to view policies, `indexer_policies:manage` to create and save one, and `indexer_policies:activate` to publish. Assigning a policy to an Indexer needs `indexers:configure`. See [Permissions](../reference/permissions.md).
- An enrolled Indexer of the policy's product. See [Enroll an Indexer](enroll-an-indexer.md).

## Create the policy

1. Open **Infrastructure** > **Indexers** and select the **Indexer Policies** tab.
2. Select **Create indexer policy**.
3. Choose the **Owning product** and enter the name.
4. Read the **Apply semantics** note, then select **Create policy**.

## Configure and save

Open the policy. The editor sections are **Information**, **Storage**, **Lifecycle Tiers**, **Security & Schema**, **Query & Ingest**, **Operations** and **Change history**. Select **Save draft**. Saving creates a draft and changes no running Indexer.

Settings take effect at different times:

| Takes effect | Settings |
| --- | --- |
| On the Indexer's next policy poll | Log level, sync intervals, ingest admission, query governor |
| On the next restart | Storage and WAL format, security posture, search macro limits, snapshot and replication settings |

## Publish

Select **Publish to indexers** and review the change. **Publication reports** shows which Indexers report the published revision. **Staged rollouts** releases the change in batches, and **Revision history** restores an earlier revision as a new draft, as for Node Policies. See [Create and publish a Node Policy](publish-a-node-policy.md).

## Apply the policy through groups

Indexer groups apply a default policy to their members. On the **Indexer Groups** tab, select **Create indexer group**, enter the **Name** (for example `cold-tier-indexers`), **Priority** and **Owning product**, and choose the **Default Indexer Policy**. Every Indexer joins the default group at enrollment. The owning product of a group cannot change after creation.

## Delete a policy

Select policies on the **Indexer Policies** tab and use the bulk **Delete** action. Policies in use are skipped.

## Next steps

- [Manage an Indexer](manage-an-indexer.md)
- [Enroll an Indexer](enroll-an-indexer.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
