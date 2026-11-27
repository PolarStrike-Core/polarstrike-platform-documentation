---
description: "Group Nodes so a group's default Node Policy applies to its members, and understand how a Node's policy is resolved."
tags: [Platform, Infrastructure, Nodes, Groups]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Group Nodes

A Node group places Nodes together so a default Node Policy applies to every member that has no policy of its own. Every realm has a **Default Group**. A Node can belong to several groups.

## Before you begin

- `nodes:read` to open **Node Groups**, and `nodes:manage` to create or change a group. See [Permissions](../reference/permissions.md).
- A published Node Policy to use as the group default. See [Create and publish a Node Policy](publish-a-node-policy.md).

## How a Node's policy is resolved

1. A policy assigned directly to the Node wins.
2. Otherwise the default policy of the Node's highest-priority group applies. On a tie, an ordinary group wins over the default group.
3. Otherwise the realm Default Group's policy applies.
4. Otherwise the Node runs built-in defaults.

## Create a group

1. Open **Infrastructure** > **Nodes** and select the **Node Groups** tab.
2. Select **Create group**.
3. Enter **Name**, for example `edge-gateways`, and a **Description**.
4. Set **Priority**. The default is 100, and a higher priority wins when a Node belongs to several groups.
5. Choose **Default Node Policy (configuration)**, or **No group policy** to let members use the tenant default.
6. Select **Create group**.

You can also place a Node in a group at enrollment, in **Node group (optional)** of the Add Node sheet.

## Manage members

1. Select the group row. **Manage node group · {name}** opens.
2. On **Members**, select **Add** next to a Node, or **Remove** next to a member.
3. Select **Done**.

The **Security policies** tab assigns Security Policies to the group. They are separate from Node Policies.

## Delete a group

Select the group, then **Delete**. Member Nodes are detached, not deleted. The realm Default Group cannot be deleted.

## Errors

| Code | Meaning |
| --- | --- |
| `NODE_GROUP_DEFAULT_POLICY_REQUIRED` | Editing the Default Group, or adding members to it, needs an active fallback policy. |
| `NODE_GROUP_POLICY_PRODUCT_MISMATCH` | The group default policy does not match the group's product. |
| `NODE_GROUP_DEFAULT_UNDELETABLE` | The Default Group cannot be deleted. |

## Next steps

- [Manage a Node](manage-a-node.md)
- [Create and publish a Node Policy](publish-a-node-policy.md)
- [Enroll a Node](enroll-a-node.md)
