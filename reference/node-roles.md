---
description: "Look up the Node roles each product provides, which products can share one host, and the roles that are named but not yet selectable."
tags: [Platform, Reference, Nodes, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Node roles

A Node runs the roles its Node Policy holds. Each role belongs to a product and is offered only while the License covers that product. The Control Plane checks the roles when a policy is saved, when a Node enrolls, and again on the Node.

## Roles you can choose

| Role | Product | What it does | Where its settings are |
| --- | --- | --- | --- |
| collector | Atlas | Collects Telemetry from the host and its sources. | The **Atlas** tab of the Node Policy |
| scanner | Keystone | Scans code, files and systems for cryptographic assets and posture. | The **Keystone** tab |
| gateway | Frontier | The inline point that AI traffic passes through and that enforces the Security Policy. | **Frontier**, **Gateway Controls** |
| engine | Frontier | Inspects requests and answers and returns a verdict. | **Frontier**, **Engine & Models** |
| ingestor | Frontier | Inspects content retrieved for AI answers. | **Frontier**, **Ingestor** |
| executor | Polaris | Runs investigation and response actions. | The **Polaris** tab |

In the Node Policy you choose products, not single roles: including a product's card includes all its roles. See [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md#create-the-policy).

## Which products can share a host

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-role-compatibility-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-role-compatibility.webp" alt="The Role compatibility matrix showing which products can share one host"></picture><figcaption><p>Role compatibility</p></figcaption></figure>

In the Create node policy sheet, **Compatibility** opens **Role compatibility**: a check mark where two products can run on one host, a cross where they cannot. A card that cannot join the ones you included says **Not with** and the product that blocks it.

| Product | Cannot share a host with |
| --- | --- |
| Frontier | Polaris |
| Polaris | Frontier |
| Atlas | None: Atlas runs beside any product |
| Keystone | None: Keystone runs beside any product |

For example, one Node can run collector, scanner, gateway, engine and ingestor. Another can run collector, scanner and executor.

## Roles that are named but not yet selectable

The platform also names these roles. No Node Policy can include them in this version:

| Role | Named for |
| --- | --- |
| protected-host | A host under protection, with no role of its own |
| management-sidecar | A management runtime that runs beside another one |
| replica-control-plane | A Control Plane replica. Replicas join through **High Availability**. See [Add a Control Plane replica](../infrastructure/add-a-replica.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Two products cannot run on the same Node | You included products that cannot share a host. | Remove one, or put them on two hosts with two policies. |
| A product's card is missing | The License does not cover it, or it is not part of this Control Plane. | Check the License. See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md). |
| A role is refused as unknown or listed twice | The policy names a role this Control Plane does not know, or names one twice. | Edit the policy's products again and save. |

## Next steps

- [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md)
- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Cross-product features](../cross-product-features.md)
