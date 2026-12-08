---
description: "Give a role to a user or a group in the current tenant from the role's page, and remove an assignment."
tags: [Platform, Identity, Roles]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Assign a role

You give a role to people from the role's own page. Its **Assigned by** section lists every user and group that holds the role, and who manages each grant. A role given to a group reaches every member of that group.

## Before you begin

- The role, built-in or custom. See [Create a custom role](create-a-role.md).
- The user or group, in the current tenant. See [Add a user](add-a-user.md) and [Create a group](create-a-group.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open a role | `roles:read` |
| Assign a role or remove an assignment | `role_bindings:manage` |

## Open the role

<figure><picture><source srcset="../.gitbook/assets/platform-access-role-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-role-detail.webp" alt="A role page with its permission, domain, assignment and high-risk counts, the Assigned by section with Assign role, and the role actions menu"></picture><figcaption><p>A role and who holds it</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Roles**, then the role.

1. **Assignments** counts the users and groups that hold the role.
2. **High-risk** counts the high and critical permissions the role grants. Give such a role to as few people as you can.
3. **Administrator**, under **Managed by**, marks a grant made here. **Assigned by** lists each **Subject** that holds the role, with its **Type** and **Scope**. A grant that single sign-on or a directory makes names that provider instead.
4. **Role actions** offers **Clone**, and **Delete role** for a custom role.
5. **Assign role** gives the role to another user or group.

## Assign the role

<figure><picture><source srcset="../.gitbook/assets/platform-access-assign-role-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-assign-role.webp" alt="The Assign role dialog with the subject type, the user to choose and Assign"></picture><figcaption><p>Assign the role</p></figcaption></figure>

Select **Assign role**. A dialog opens.

1. **Subject type** is **User** or **Group**.
2. **User** or **Group** picks who gets the role. Type to search.
3. **Assign** gives the role. It applies to the whole current tenant, at once.

## Remove an assignment

1. In **Assigned by**, find the user or group.
2. Select the bin icon at the end of the row, then confirm with **Remove**.

They lose the access the role gave them, at once. A grant made by single sign-on or a directory cannot be removed here: its bin icon is greyed out. Change the provider's mapping or the person's directory membership instead.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You cannot grant roles or permissions you do not hold yourself.** | The role grants a permission you do not have. | Ask someone who holds every permission of the role. |
| **Assign role** is greyed out | You lack the permission to assign roles. Point at the button to read why. | Ask an administrator. |
| **Change the identity provider mapping or directory membership to remove this grant.** | Single sign-on or a directory made the grant. | Change the mapping in the provider, or disable the account. See [Configure OIDC single sign-on](configure-oidc.md). |

## Next steps

- [Create a group](create-a-group.md)
- [Run an access review](run-an-access-review.md)
- [See who has access](access-overview.md)
