---
description: "Look up the Node roles each product provides, which roles can share a host, and the roles that are declared but not yet selectable."
tags: [Platform, Reference, Nodes, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Node roles

A Node runs the roles its Node Policy publishes. Each role belongs to a product, and a role is offered only when its product is licensed. The Control Plane checks the roles when you save a policy, when a Node enrolls, and again on the Node.

## Selectable roles

| Role | Product | Runs | Node Policy tab |
| --- | --- | --- | --- |
| `collector` | Atlas | Telemetry collection | **Atlas** > **Collector** |
| `scanner` | Keystone | Posture and asset scanning | **Keystone** > **Scanner** |
| `gateway` | Frontier | The inline enforcement point for AI traffic | **Frontier** > **Gateway Controls** |
| `engine` | Frontier | The inspection engine that produces a verdict | **Frontier** > **Engine & Models** |
| `ingestor` | Frontier | Retrieved-content inspection | **Frontier** > **Ingestor** |
| `executor` | Polaris | Investigation and action execution | **Polaris** |
| `breaker` | Breaker | Offensive campaign execution | **Breaker** |

## Which roles can share a host

Including a product includes its roles. These product pairs cannot run on the same Node:

| Product | Cannot share a host with |
| --- | --- |
| Breaker | Keystone, Frontier, Polaris |
| Frontier | Breaker, Polaris |
| Polaris | Breaker, Frontier |
| Keystone | Breaker |
| Atlas | None |

For example, one Node can run `collector`, `scanner`, `gateway`, `engine` and `ingestor`. Another can run `collector` and `breaker`, or `collector`, `scanner` and `executor`. In the policy editor, a blocked product shows **Not with {product}**, and **Compatibility** opens the **Role compatibility** matrix.

## Declared roles that are not selectable

The platform role vocabulary also declares these names. No Node Policy can include them on this release:

| Role | Declared for |
| --- | --- |
| `sensor` | Ranger endpoint detection |
| `integrity` | Hardcopy file integrity monitoring |
| `protected-host` | A host under protection, with no active role runtime |
| `management-sidecar` | A co-located management runtime |
| `replica-control-plane` | A Control Plane replica. Replicas join through **High Availability** instead. See [Add a Control Plane replica](../infrastructure/add-a-replica.md). |

## Errors

| Message | Meaning |
| --- | --- |
| `VALIDATION_001` "Unknown runtime role: {role}" | The role is not in the Node role contract. |
| `VALIDATION_001` "Duplicate runtime role: {role}" | The role is listed twice. |
| `VALIDATION_001` "{A} and {B} cannot run on the same Node" | Two included products cannot share a host. |
| `VALIDATION_001` "A selected Node role is unavailable in this CP composition" | The role's product is not part of this Control Plane. |

## Related

- [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md)
- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Cross-product features](../cross-product-features.md)
