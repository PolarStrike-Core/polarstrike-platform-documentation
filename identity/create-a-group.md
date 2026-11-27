---
description: "Create a local group, add members, and choose the roles every member inherits."
tags: [Platform, Identity, Groups]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a group

A group gives the same roles to several users. Every member inherits the roles bound to the group. **Management** > **Groups** lists local groups and the groups imported from a directory or provisioned by SCIM.

## Before you begin

- `groups:read` to open **Groups**, and `groups:manage` to create a group or change its roles. See [Permissions](../reference/permissions.md).
- The users and roles you want to use, in the current realm. See [Add a user](add-a-user.md) and [Create a custom role](create-a-role.md).

## Create the group

1. Open **Management** > **Groups** and select **Create group**.
2. In **Create local group**, enter **Name** and an optional **Description**.
3. Optional: choose **Initial members** and **Initial roles**.
4. Select **Create group**.

## Change members and roles

1. Select the group row, then **Manage roles**.
2. In **Access for {name}**, add or remove members. Membership of a directory group is synchronized by its provider and cannot be edited here.
3. Tick the roles under **Assigned roles**.
4. Select **Save roles**.

{% hint style="warning" %}
Saving replaces the whole set: what is ticked becomes the entire set, and anything left unticked is removed. If a role binding of the group reaches less than the whole tenant, the save is blocked. Change that binding from the role's **Assigned to** table instead.
{% endhint %}

## Delete the group

Select the group row, then **Delete**, and confirm with **Delete group**. Members lose the access the group gave them. A directory-synced group can reappear on the next synchronization.

## Errors

| Code | Meaning |
| --- | --- |
| `PRIVILEGE_ESCALATION_DENIED` | A role grants a permission you do not hold. |
| `ROLE_BINDING_EDIT_REQUIRED` | A scoped or conditional binding blocks a whole-set save. |
| `MEMBERSHIP_CHANGED` | The group changed while you edited it. Reload and review. |
| `VALIDATION_001` "directory group membership is managed by its identity provider" | You tried to change a directory group's members. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Connect an LDAP directory](connect-ldap.md)
- [Run an access review](run-an-access-review.md)
