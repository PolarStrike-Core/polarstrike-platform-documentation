---
description: "Create a Node Policy with the roles a host runs, set each role's settings, and publish it to its Nodes at once or in staged batches."
tags: [Platform, Infrastructure, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-12-11"
---

# Create and publish a Node Policy

A Node Policy is everything a Node runs: its roles and the settings of each role. The Control Plane keeps it, every Node fetches its own policy and applies it, and changes made on the host are put back. Saving changes nothing on a Node: only publishing does.

| You want to | Read |
| --- | --- |
| See every Node Policy | [Find a Node Policy](#find-a-node-policy) |
| Start a new policy | [Create the policy](#create-the-policy) |
| Change what a policy sets | [Edit and save a draft](#edit-and-save-a-draft) |
| Send a change to the Nodes | [Publish to Nodes](#publish-to-nodes) |
| Send it to a few Nodes at a time | [Publish in staged batches](#publish-in-staged-batches) |
| Go back to an earlier revision | [Restore an earlier revision](#restore-an-earlier-revision) |

## Find a Node Policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-policies.webp" alt="The Node Policies tab with four Node Policies, their description, status, number of Nodes and revision"></picture><figcaption><p>Node Policies</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select the **Node Policies** tab. Each row shows the policy's description, **Status**, how many **Nodes** run it and its **Revision**, which grows by one with each save.

1. **Status**: shows only the policies in the states you pick. Only an active policy with published roles can be chosen for a Node.
2. **Create node policy**: starts a new policy. See [Create the policy](#create-the-policy).
3. **Policy name**: opens the policy editor.

A policy that Nodes use, or the default policy, cannot be deleted. Reassign its Nodes first.

## Create the policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-policy-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-policy-create.webp" alt="The Create node policy sheet with Frontier included, Polaris marked as not able to share the host, the compatibility matrix button, the policy name and the Create policy button"></picture><figcaption><p>Create a Node Policy</p></figcaption></figure>

1. **Node roles**: tick a role on the card of each product the host serves. Ticking one includes the whole card with all its roles, and the card reads **Included**. A product appears only when the License covers it.
2. **Compatibility**: opens **Role compatibility**, which shows which products can share one host.
3. **Not with**: a card that cannot share a host with one you included names the product that blocks it, and cannot be ticked.
4. **Name**: the policy name, for example `edge-gateways`. **Description**, **Environment** and **Log level** are optional.
5. **Create policy**: creates the policy. Then open it to set what it does.

For one host that collects Atlas Telemetry, scans for Keystone and guards AI traffic, include Atlas, Keystone and Frontier. The policy then runs the collector, scanner, gateway and engine roles. See [Node roles](../reference/node-roles.md).

## Edit and save a draft

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-policy-editor-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-policy-editor.webp" alt="The Node Policy editor with its sections grouped under Core and each included product, and the Publication reports, Revision history, Staged rollouts, Publish and Save draft buttons"></picture><figcaption><p>The Node Policy editor</p></figcaption></figure>

1. **Core**: the sections every Node has, at the top of the section list. A group follows for each included product, with the settings of its roles.
2. **Publication reports**: which Nodes report the published revision.
3. **Revision history**: earlier revisions and their restoration.
4. **Staged rollouts**: publishes to a few Nodes at a time.
5. **Publish to**: sends the saved draft to the Nodes. The button names its targets.
6. **Save draft**: saves your changes as a new draft revision. **Discard changes** beside it drops them.

| Group | Sections |
| --- | --- |
| **Core** | **Information** (name, roles and environment), **Core Runtime** (Telemetry, collection and sync), **Request Limits**, **Updates** (how the Nodes take new versions), **Tamper Protection**, **Usage** (where the policy is assigned) and **History** (its change trail). |
| **Atlas** | The collector role. |
| **Keystone** | The scanner role. |
| **Frontier** | **Gateway Controls** (its **Routes** are the upstream providers every Gateway Node of the policy forwards AI traffic to), **Behavioral Circuit**, **Resilience**, **Engine & Models** and **East-west TLS**. |

In **Updates**, **Mode** decides which new versions the Nodes take by themselves, from none (`manual`) to every one (`latest`), or one **Pinned version**. **Channel**, **Maintenance window**, **Max parallel nodes** and **Drain timeout (s)** shape when and how fast they update. In **Tamper Protection**, **Require an uninstall token to remove assigned Nodes** stops anyone removing the software from a host without an uninstall token.

Values that belong to one host, such as its bind addresses, are set on the Node, never in the policy. Publish and history buttons stay unavailable while you have unsaved changes.

## Publish to Nodes

1. Select **Publish to** followed by the targets.
2. In **Review publication**, read **Policy field changes**, every value that changes, and **Intended targets**, every Node that receives the new revision.
3. Select **Publish reviewed change**.

The bar reports how many targets already run the new revision. **Publication reports** shows each Node's answer.

{% hint style="success" %}
On **Infrastructure**, **Nodes**, each target shows the new revision under **Node policy** and **Reported applied** under **Policy application**.
{% endhint %}

## Publish in staged batches

1. Save the draft, then select **Staged rollouts**.
2. Set **Targets per batch**: how many Nodes receive the revision in each batch, from 1 to 1000.
3. Set **Stabilization (seconds)**: how long each batch must report the new revision before the next one may start, up to one day.
4. Select **Review and start rollout**. The same review as a publication opens. Select **Start reviewed rollout** to release the first batch.

**Active rollouts**, in the same dialog, lists the rollouts of the policy; **Include completed** adds the finished ones.

After each batch, check the reports, enter the reason and select **Advance one batch**. **Pause releases**, **Resume releases** and **Withdraw staged changes** are there at every step.

## Restore an earlier revision

Select **Revision history**, choose a revision, select **Review restoration**, then **Restore reviewed draft**. The old revision becomes a new draft. Publish it to send it to the Nodes.

## Who can do what

| You want to | Permission |
| --- | --- |
| See Node Policies | `nodes:read` |
| Create a policy and save drafts | `nodes:manage` |
| Publish, stage or restore | `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Two products cannot run on the same Node | You included products that cannot share a host. | Remove one card, or use two policies on two hosts. Select **Compatibility** to check. |
| "A newer revision is available. Discard changes to load it, then review before saving." | Someone saved the policy after you opened it. | Select **Discard changes**, then make your change again on the newest revision. |
| A role cannot change on an active policy | The roles of a policy in use cannot change in place. | Create a new policy with the roles you need and assign it to the Nodes. |
| A product's sections are read-only | The License keeps that product read-only. | See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md). |
| A target never reports the new revision | The Node is offline, or could not apply a part of the policy. | Open the Node's **Policy** section. See [Manage a Node](manage-a-node.md). |

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Group Nodes](group-nodes.md)
- [Node roles](../reference/node-roles.md)
