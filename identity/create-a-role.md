---
description: "Build a least-privilege custom role from the permission catalog, clone a built-in role, and change or delete a custom role."
tags: [Platform, Identity, Roles, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create a custom role

A role bundles permissions. **Roles**, under **Identity & Access** in the navigation menu, lists the built-in roles that the platform manages and the custom roles you create. Use a custom role to give a job exactly the permissions it needs, and nothing more.

| You want to | Read |
| --- | --- |
| Find a role | [Find a role](#find-a-role) |
| Build a role from permissions | [Create the role](#create-the-role) |
| Start from a built-in role | [Copy a built-in role](#copy-a-built-in-role) |
| Change or delete a custom role | [Change a custom role](#change-a-custom-role) |

## Before you begin

- The permissions you plan to include. You can only include permissions you hold yourself. See [See who has access](access-overview.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open **Roles** and read a role | `roles:read` |
| Create, clone, change or delete a role | `roles:manage` |

## Find a role

<figure><picture><source srcset="../.gitbook/assets/platform-access-roles-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-roles.webp" alt="The Roles list with search, the Type filter, Create role, and each role with its description, type, protection and number of permissions"></picture><figcaption><p>Roles</p></figcaption></figure>

1. **Search roles** finds a role by its name or description.
2. **Type** shows only **Built-in** or only **Custom** roles.
3. **Create role** opens a new, empty role.

Each row shows what the role is for, whether it is **Built-in** or **Custom**, whether it is **Protected**, and how many **Permissions** it grants. Select a row to open the role.

## Create the role

<figure><picture><source srcset="../.gitbook/assets/platform-access-new-role-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-new-role.webp" alt="A new role page marked Draft, with its name and description, the permissions not in the role and those included, and Create role"></picture><figcaption><p>A new role</p></figcaption></figure>

Select **Create role** in the list. The new role opens marked as a draft.

1. **Draft** marks a role that does not exist yet. Nothing is saved until you create it.
2. **Name** is the role's name, up to 120 characters. **Description**, next to it, says what the role is for.
3. **Permissions not in the role** lists everything you can add. Find a permission with **Search permissions**, or filter by **Domain** and **Risk**. Select a row and choose **Include** with the permission's name, or tick several rows and select **Include** to add them together.
4. **Included in the role** lists what the role will grant. Select a row and choose **Remove** to take a permission out.
5. **Create role** creates it. Confirm with **Create role**. The button stays greyed out until the role has a name and at least one permission.

Once created, the role page counts its **Permissions**, the **Domains** they cover, its **Assignments** and its **High-risk** permissions at the top. Next, give the role to people. See [Assign a role](assign-a-role.md).

{% hint style="info" %}
For a read-only infrastructure role, filter by the infrastructure domains and include only the permissions whose name ends in `:read`.
{% endhint %}

## Copy a built-in role

Built-in and protected roles cannot be changed or deleted. Their **Protection** reads **Managed by the platform**. To start from one, open it, select **Role actions** (the three dots) and choose **Clone**. The copy is a custom role you can change. **Clone** is greyed out for a role that includes deny or conditional rules.

## Change a custom role

1. Open the role and select **Edit**. Confirm with **Edit**.
2. Change the name, the description or the permissions.
3. Select **Save role** and confirm. **Discard changes** throws your edits away.

People and groups with the role get the new permissions at once.

To delete a custom role, select **Role actions** and choose **Delete role**. Everyone who held it loses the access it gave, at once. This cannot be undone.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This role changed while you were editing.** | Someone else saved the role first. | Select **Reload role** and make your change again. |
| **You cannot grant roles or permissions you do not hold yourself.** | The role includes a permission you do not have. | Remove that permission, or ask someone who holds it. |
| **Edit** and **Role actions** are missing | The role is built-in or protected. | Clone it and change the copy. |
| **An identity provider still assigns this role. Update its configuration before deleting the role.** | A single sign-on provider or directory gives this role to its users. | Change that provider's default role or group mapping first. |

## Next steps

- [Assign a role](assign-a-role.md)
- [See who has access](access-overview.md)
- [Run an access review](run-an-access-review.md)
