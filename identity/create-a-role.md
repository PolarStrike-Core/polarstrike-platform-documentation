---
description: "Build a least-privilege custom role from the permission catalog, clone a built-in role, and change or delete a custom role."
tags: [Platform, Identity, Roles, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a custom role

A role bundles permissions. **Management** > **Roles** lists built-in roles, which the platform manages, and custom roles, which you create. Use a custom role to grant only the permissions a job needs.

## Before you begin

- `roles:read` to open **Roles**, and `roles:manage` to create or change a role. See [Permissions](../reference/permissions.md).
- The permissions you plan to include. You can include only permissions you hold yourself. See [Realms and scopes](../concepts/realms-and-scopes.md).

## Create the role

1. Open **Management** > **Roles** and select **Create role**.
2. Under **Role details**, enter **Name** (1 to 120 characters) and an optional **Description**.
3. In the permissions picker, search or filter **Permissions not in the role** by **Domain** and **Risk**.
4. Select **Include** on each permission, or select several rows and choose **Include {n}**.
5. Check **Included in the role**. Select **Remove** to take a permission out.
6. Select **Create role**, then confirm with **Create role**.

The indicator band shows the number of **Permissions**, the **Domains** covered, the **Assignments** and the **High-risk** permissions.

For example, a read-only infrastructure role could include `nodes:read`, `indexers:read` and `updates:read`. The built-in `node_operator` role already covers Node and Indexer administration.

## Copy a built-in role

Built-in and protected roles cannot be edited or deleted. Their details read "Built-in role, managed by the platform. Clone it to make an editable copy." Open the role, open **Role actions** and select **Clone**. The copy is named **Clone of {name}**. **Clone** is disabled for a role that includes deny or conditional rules.

## Change a custom role

1. Open the role and select **Edit**, then confirm with **Edit**.
2. Change the name, description or permissions.
3. Select **Save role**, then confirm with **Save role**.

Users and groups with the role get the updated permissions immediately. If someone else changed the role meanwhile, select **Reload role** and redo your change.

## Delete a custom role

Open **Role actions** and select **Delete role**. Users and groups lose the access the role gave them. A role that an identity provider still assigns cannot be deleted until you update the provider configuration.

## Errors

| Code | Meaning |
| --- | --- |
| `ROLE_NAME_TAKEN` | Another role in this realm already has this name. |
| `ROLE_PERMISSION_001` | No permission, an unknown permission, or an edit to a built-in or protected role. |
| `ROLE_CHANGED` | The role changed since you opened it. Reload it. |
| `PRIVILEGE_ESCALATION_DENIED` | The role includes a permission you do not hold. |
| `CONFLICT` "An identity provider still assigns this role." | Update the provider's default role or group mapping first. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Permissions](../reference/permissions.md)
- [Run an access review](run-an-access-review.md)
