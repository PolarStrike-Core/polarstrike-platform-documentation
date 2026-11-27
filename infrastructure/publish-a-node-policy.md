---
description: "Create a Node Policy with the roles a host runs, configure each product's role settings, and publish it to Nodes, at once or in staged batches."
tags: [Platform, Infrastructure, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create and publish a Node Policy

A Node Policy is the configuration a Node runs: its roles and every role's settings. The Control Plane owns it. A Node fetches its resolved policy, renders its managed `polarstrike-node.toml` and applies it. Edits made on the host are reverted.

## Before you begin

- `nodes:read` to open Node Policies, `nodes:manage` to create and save one, and `policies:activate` to publish. See [Permissions](../reference/permissions.md).
- A license for each product whose roles the policy includes. A role appears only when its product is licensed. See [Licensing states](../concepts/licensing-states.md).
- The roles you need and the pairs that cannot share a host. See [Node roles](../reference/node-roles.md).

## Create the policy

1. Open **Infrastructure** > **Nodes** and select the **Node Policies** tab.
2. Select **Create node policy**.
3. Under **Node roles**, include each product card you need. A product that cannot share a host with an included one shows **Not with {product}**. Select **Compatibility** to see the full matrix.
4. Enter **Name**, and optionally **Description**, **Environment** and **Log level**.
5. Select **Create policy**.

<figure><picture><source srcset="../.gitbook/assets/platform-node-policies-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-node-policies.png" alt="The Node Policies tab with the realm's Node Policies, their status, assigned Nodes and revision"></picture><figcaption><p>Node Policies with their status and revision.</p></figcaption></figure>

For one host that collects Atlas Telemetry, scans with Keystone and protects AI traffic, include Atlas, Keystone and Frontier. The policy then runs `collector`, `scanner`, `gateway`, `engine` and `ingestor`.

## Configure the policy

Open the policy. The editor has the tab **Core** first, then one tab per included product.

| Tab | Sections |
| --- | --- |
| **Core** | **Information**, **Core Runtime**, **Request Limits**, **Updates**, **Tamper Protection**, **Usage**, **History** |
| **Atlas** | **Collector** |
| **Keystone** | **Scanner** |
| **Frontier** | **Gateway Controls**, **Behavioral Circuit**, **Resilience**, **Engine & Models**, **East-west TLS**, **Ingestor** |

In **Updates**, **Mode** is `manual`, `security_only`, `minor_and_security`, `latest` or `pinned`. **Tamper Protection** offers "Require an uninstall token to remove assigned Nodes". Host-specific values such as bind addresses are set on each Node, not in the policy.

Select **Save draft**. Saving creates a draft revision and changes no running Node.

## Publish to Nodes

1. Select **Publish to nodes**.
2. In **Review publication: {name}**, read **Policy field changes** and **Intended targets**.
3. Select **Publish reviewed change**.

The bar reads **Publishing / observing…**, then reports how many fresh target reports match the published revision. **Publication reports** shows the details.

{% hint style="success" %}
On **Infrastructure** > **Nodes**, each target Node shows the new revision in **Node policy** and **Reported applied** in **Policy application**.
{% endhint %}

## Publish in staged batches

1. Select **Staged rollouts**.
2. Set **Targets per batch** (1 to 1000) and **Stabilization (seconds)** (0 to 86400).
3. Select **Review and start rollout**, then **Start reviewed rollout**.
4. After each batch, check the reports, enter a **Reason for the next action** and select **Advance one batch**. **Pause releases**, **Resume releases** and **Withdraw staged changes** are available at each step.

## Restore an earlier revision

Select **Revision history**, choose a revision, select **Review restoration**, then **Restore reviewed draft**. The restored revision becomes a new draft. Publish it to apply it.

## Errors

| Code or message | Meaning |
| --- | --- |
| `VALIDATION_001` "{A} and {B} cannot run on the same Node" | Two included products cannot share a host. |
| `CONFLICT` "policy revision changed; reload the policy and review your changes before saving" | Someone saved a newer revision. Discard changes to load it. |
| `CONFLICT` "deactivate the policy before changing its Node role" | Roles of an active policy cannot change in place. |
| `POLICY_NODE_PRODUCT_MISMATCH` | A Node does not run the product the policy targets. |
| `PRODUCT_SOFT_LOCKED` | The product is read-only under the license. |

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Group Nodes](group-nodes.md)
- [Node roles](../reference/node-roles.md)
