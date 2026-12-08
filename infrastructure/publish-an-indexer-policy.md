---
description: "Create an Indexer Policy for Atlas or Forecast Indexers, set storage, tiers and query limits, publish it, and apply it through Indexer groups."
tags: [Platform, Infrastructure, Indexers, Indexer Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Publish an Indexer Policy

An Indexer Policy is the whole configuration of the Indexers that run it: storage, data tiers, security, query and ingest limits, and operations. Each policy belongs to one product, Atlas or Forecast. Saving creates a draft and changes no running Indexer; only publishing does.

| You want to | Read |
| --- | --- |
| See every Indexer Policy | [Find an Indexer Policy](#find-an-indexer-policy) |
| Start a new policy | [Create the policy](#create-the-policy) |
| Change what a policy sets, and publish it | [Edit, save and publish](#edit-save-and-publish) |
| Apply one policy to many Indexers | [Apply it through a group](#apply-it-through-a-group) |

## Find an Indexer Policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-policies.webp" alt="The Indexer Policies tab listing the Indexer Policies with their owning product, status, revision and assigned Indexers"></picture><figcaption><p>Indexer Policies</p></figcaption></figure>

Open **Infrastructure**, **Indexers** and select the **Indexer Policies** tab.

1. **Product**: shows only the policies of Atlas or of Forecast. **Status** beside it keeps **Active** or **Draft** policies.
2. **Create indexer policy**: starts a new policy. See [Create the policy](#create-the-policy).
3. **Policy name**: opens the policy editor.

To delete policies, select them and choose **Delete**. Policies that Indexers use are skipped.

## Create the policy

1. Select **Create indexer policy**.
2. Choose the owning product and enter the **Name**. **Description**, **Environment** and **Log level** are optional.
3. Read the note on when settings apply, then select **Create policy**.

The owning product cannot change later. Open the policy to set the rest.

## Edit, save and publish

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-policy-editor-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-policy-editor.webp" alt="The Indexer Policy editor with its sections for information, storage, lifecycle tiers, security, query and ingest, operations and change history, and its Publish and Save draft buttons"></picture><figcaption><p>The Indexer Policy editor</p></figcaption></figure>

1. **Storage**: one of the editor's sections. The table below lists them all.
2. **Publish to**: sends the saved draft to the Indexers that run the policy. A review of every changed value and every target opens first; confirm it to publish.
3. **Save draft**: saves your changes as a new draft revision.

| Section | What it sets |
| --- | --- |
| **Information** | Name, description, environment and logging. |
| **Storage** | The storage format, compression, retention, flush and write-ahead log. |
| **Lifecycle Tiers** | The warm, cold and frozen tiers, the frozen archive and the local restore cache, and rollups. |
| **Security & Schema** | Connection security, field mappings and field and document restrictions. |
| **Query & Ingest** | Ingest admission, query limits and memory, background jobs, search macro limits and query audit. |
| **Operations** | Replication, snapshots, self-monitoring and the names of the host settings that hold secrets. |
| **Change history** | Every recorded change to the policy, by whom and from where. |

Settings take effect at two moments:

| Takes effect | Settings |
| --- | --- |
| At the Indexer's next policy check | Log level, sync intervals, ingest admission and query limits |
| At the Indexer's next restart | Storage and write-ahead log format, security, search macro limits, snapshots and replication |

**Publication reports** shows which Indexers report the published revision. **Staged rollouts** releases a change to a few Indexers at a time, and **Revision history** brings back an earlier revision as a new draft, as for Node Policies. See [Create and publish a Node Policy](publish-a-node-policy.md#publish-in-staged-batches).

{% hint style="info" %}
A secret is never stored in the policy. The field holds the name of the setting on the Indexer host that carries it.
{% endhint %}

## Apply it through a group

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-groups-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-groups.webp" alt="The Indexer Groups tab listing the Indexer groups with their owning product, default Indexer Policy, priority and members"></picture><figcaption><p>Indexer Groups</p></figcaption></figure>

An Indexer group hands its default policy to every member without a policy of its own. Every Indexer joins the default group at enrollment.

1. **Create group**: asks for the **Name**, for example `cold-tier-indexers`, the **Priority**, the owning product and the **Default Indexer Policy**. The owning product cannot change later.
2. **Group name**: opens the group to edit its details and manage its members in one place.

When an Indexer belongs to several groups, the group with the higher priority decides. An Indexer with its own policy keeps it. See [Manage an Indexer](manage-an-indexer.md#change-its-policy).

## Who can do what

| You want to | Permission |
| --- | --- |
| See Indexer Policies | `indexer_policies:read` |
| Create policies and save drafts | `indexer_policies:manage` |
| Publish, stage or restore | `indexer_policies:activate` |
| Assign a policy to an Indexer | `indexers:configure` |
| Create and change Indexer groups | `indexer_groups:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Fix the field mapping errors before saving." or another "Fix the ..." message | A value in that section is not valid. | Open the section the message names and correct the marked fields. |
| A policy cannot be deleted | Indexers use it. | Assign another policy to them first. |
| A setting did not change on the Indexer | It takes effect at the next restart. | Restart the Indexer, or wait for its planned restart. |
| A target never reports the new revision | The Indexer is offline or could not apply the policy. | Open the Indexer's **Policy** section. |

## Next steps

- [Manage an Indexer](manage-an-indexer.md)
- [Enroll an Indexer](enroll-an-indexer.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
