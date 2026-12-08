---
description: "Read the Identity & Access overview to see who uses the tenant, how they sign in, which roles grant the most and which API keys are in use, and look up any permission."
tags: [Platform, Identity, Roles, Permissions]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# See who has access

The **Overview** of **Identity & Access** shows who uses the current tenant, how they sign in, which roles grant the most, and which API keys are in use. **Permissions** lists every permission a role can grant. Start here before you build a role or run an access review.

## Who can do what

| Action | Permission |
| --- | --- |
| See the users charts and **Last sign-ins** | `users:read` |
| See **Permissions by role (count)** | `roles:read` |
| See **API keys in use** | `api_keys:read` |
| Open **Permissions** | `permissions:read` |

A chart you lack the permission for says so in its own panel. The others still show.

## Read the overview

<figure><picture><source srcset="../.gitbook/assets/platform-access-access-overview-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-access-overview.webp" alt="The Identity and Access overview with charts of users by status, users by sign-in and permissions by role, the last sign-ins, the API keys in use and Export"></picture><figcaption><p>Who has access, at a glance</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Overview**.

1. **Users by status (count)** counts the users of the tenant by status: **Active**, **Disabled**, **Locked** or **Pending**.
2. **Users by sign-in (count)** counts the users by how they sign in: **PolarStrike** for a password, or **OIDC**, **SAML**, **LDAP** or **SCIM**.
3. **Permissions by role (count)** ranks the roles by how many permissions they grant. The longest bars are the roles to give out with the most care.
4. **Last sign-ins** lists who signed in most recently, with their status. Select a person to open their account, or **Users** for the whole list.
5. **API keys in use** lists the active API keys, the most recently used first, and when each expires. **API keys** opens the full list.
6. **Export** downloads the page as a PDF report.

Point at a bar or a slice to read its exact count. In **Platform administration**, a chart **People by tenant (count)** also shows how people spread across your tenants.

## Look up a permission

<figure><picture><source srcset="../.gitbook/assets/platform-access-permissions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-permissions.webp" alt="The Permissions list with search, the Domain and Risk filters, and each permission with its domain, risk and the number of routes it governs"></picture><figcaption><p>Every permission</p></figcaption></figure>

Under **Identity & Access**, select **Permissions**.

1. **Search permissions** finds a permission by its name, its domain or its description.
2. **Domain** shows only the permissions of the domains you choose, such as **Account** or **Access Review**.
3. **Risk** shows only the permissions of the risk levels you choose. Roles count **High** and **Critical** permissions as high-risk.

Each row shows the permission's **Domain**, its **Risk** and its **Governed routes**: how many Console operations it controls. Select a row to read what the permission allows. A permission name, such as `alerts:read`, is what you include in a role and what **Who can do what** names on every page of this guide.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You do not have permission to do this** in a panel | Your roles do not include the permission that chart reads. | Ask an administrator for the permission in **Who can do what**. |
| **Users by status (count)** shows fewer people than you expect | The overview counts the current tenant only. | Switch tenant with the scope switcher, or open **Platform administration**. See [Switch between tenants](../realms/switch-scope.md). |
| **Unavailable** in **Governed routes** | The list of operations could not be read. The permissions themselves are fine. | Refresh the page. |

## Next steps

- [Create a custom role](create-a-role.md)
- [Run an access review](run-an-access-review.md)
- [Create an API key](create-an-api-key.md)
