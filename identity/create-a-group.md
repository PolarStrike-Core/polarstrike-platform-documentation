---
description: "Find groups, create a local group with its first members and roles, change who is in it and what it grants, and delete it."
tags: [Platform, Identity, Groups]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create a group

A group gives the same roles to several people at once: every member inherits the roles the group holds. **Groups**, under **Identity & Access** in the navigation menu, lists the local groups you create here, and the groups that come from a directory or from SCIM provisioning.

| You want to | Read |
| --- | --- |
| Find a group | [Find a group](#find-a-group) |
| Create a group | [Create the group](#create-the-group) |
| Change members and roles | [Change members and roles](#change-members-and-roles) |
| Delete a group | [Delete the group](#delete-the-group) |

## Before you begin

- The people and roles you want to use, in the current tenant. See [Add a user](add-a-user.md) and [Create a custom role](create-a-role.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open **Groups** | `groups:read` |
| Create a group, change its members or roles, or delete it | `groups:manage` |

## Find a group

<figure><picture><source srcset="../.gitbook/assets/platform-access-groups-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-groups.webp" alt="The Groups list with search, Create group, and local, directory and SCIM groups with their mapping reference, external ID and source"></picture><figcaption><p>Groups</p></figcaption></figure>

1. **Search groups** finds a group by name, description or source.
2. **Create group** creates a local group.
3. **Mapping reference** is the directory group a group mirrors. A local group shows **Not mapped**.
4. **Source** says where the group comes from: **local** for a group made here, **ldap** for a directory group, **scim** for a provisioned group.

**External ID** is the group's identifier at its provider. A provisioned group adds **Provisioned by a SCIM client**. Select a row to open the group.

## Create the group

<figure><picture><source srcset="../.gitbook/assets/platform-access-create-group-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-create-group.webp" alt="The Create local group sheet with name, description, the initial members and initial roles tables, and the Create group button"></picture><figcaption><p>Create a local group</p></figcaption></figure>

Select **Create group**. **Create local group** opens.

1. **Name** is how the group appears to members and administrators.
2. **Description** says what the group is for. It is optional.
3. **Initial members** lists the people of the tenant. Tick **Include** on each person to add. Search, filters and pages keep what you ticked.
4. **Initial roles** lists the roles the members will inherit. A role marked **Outside your permissions** grants something you do not hold, and cannot be ticked.
5. **Create group** creates the group with the members and roles you ticked. Both are optional.

## Change members and roles

<figure><picture><source srcset="../.gitbook/assets/platform-access-group-access-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-group-access.webp" alt="The Access sheet of a group with its members, Save memberships, the roles it grants, Save roles and More actions"></picture><figcaption><p>Members and roles of a group</p></figcaption></figure>

Select the group in the list. **Access for** the group opens.

1. **Members** lists the people of the tenant. Tick or untick people.
2. **Save memberships** saves the members.
3. **Assigned roles** lists the roles every member inherits. Tick or untick roles.
4. **Save roles** saves the roles.
5. **More actions** holds **Delete group**.

{% hint style="warning" %}
**Save roles** replaces the whole set: what is ticked becomes the group's roles, and anything unticked is removed. When one of the group's role assignments reaches less than the whole tenant, the save is greyed out. Change that assignment from the role's page instead. See [Assign a role](assign-a-role.md).
{% endhint %}

The members of a directory or provisioned group are kept in step by its provider and cannot be changed here.

## Delete the group

In the group's sheet, select **More actions**, then **Delete group**, and confirm with **Delete group**. Members lose the access the group gave them. A directory group can come back at the next synchronization.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Memberships changed while you were editing.** | Someone else changed the members first. | Select **Show the current memberships** and make your change again. |
| **Membership is synchronized by this group's identity provider.** | The group comes from a directory or SCIM. | Change the members at the provider. |
| **You cannot grant roles or permissions you do not hold yourself.** | A role you ticked grants a permission you do not have. | Untick that role, or ask someone who holds it. |
| **Save roles** is greyed out | One of the group's role assignments is confined to one resource or has conditions. Point at the button to read why. | Change that assignment from the role's page. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Connect an LDAP directory](connect-ldap.md)
- [Run an access review](run-an-access-review.md)
