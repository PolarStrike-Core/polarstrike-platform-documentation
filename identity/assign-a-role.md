---
description: "Grant a role to a user or a group in the current realm, and remove a role assignment."
tags: [Platform, Identity, Roles]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Assign a role

You assign roles from the role's own page. The **Assigned to** table there lists every user and group that holds the role and who manages each grant.

## Before you begin

- `roles:read` to open the role, and `role_bindings:manage` to read and change its assignments. See [Permissions](../reference/permissions.md).
- The role, built-in or custom. See [Create a custom role](create-a-role.md).
- The user or group, in the current realm. See [Add a user](add-a-user.md) and [Create a group](create-a-group.md).

## Assign the role

1. Open **Management** > **Roles** and select the role.
2. In **Assigned to**, select **Assign**.
3. In **Assign role**, choose the **Subject type**: **User** or **Group**.
4. Choose the subject in **Choose a user** or **Choose a group**.
5. Select **Assign**.

The Console binds the role at tenant scope, so it applies to the whole current realm. A group assignment reaches every member of the group.

## Remove an assignment

1. In **Assigned to**, find the subject.
2. Select **Remove** and confirm with **Remove**.

The subject loses the access the role granted. A grant managed by an identity provider shows **{KIND} provider** in **Managed by** and cannot be removed here: "Change the identity provider mapping or directory membership to remove this grant."

## Errors

| Code | Meaning |
| --- | --- |
| `PRIVILEGE_ESCALATION_DENIED` | The role grants a permission you do not hold. The Console shows **The service refused this grant**. |
| `NOT_FOUND` | The subject is not in this realm. |
| `CONFLICT` "This grant is managed by an identity provider." | Change the provider mapping or directory membership, or disable the account. |

## Next steps

- [Create a group](create-a-group.md)
- [Run an access review](run-an-access-review.md)
- [Permissions](../reference/permissions.md)
