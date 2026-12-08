---
description: "Create a tenant in Platform administration, choose its slug and starting status, and find it in the scope menu."
tags: [Platform, Realms, Tenants]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create a tenant

A tenant holds one organization's people, hosts and data apart from every other tenant. Platform administrators create tenants in **Platform administration**, on the **Tenants** page.

## Before you begin

- A platform role that may create tenants, for example **Super Admin** or **Platform Operator**. See [Realms and scopes](../concepts/realms-and-scopes.md).
- **Platform administration** chosen in the scope menu. See [Switch realm or platform scope](switch-scope.md).

## Open the Tenants page

<figure><picture><source srcset="../.gitbook/assets/platform-access-tenants-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-tenants.webp" alt="The Tenants list in Platform administration with search, Create tenant and each tenant with its slug and status"></picture><figcaption><p>Tenants</p></figcaption></figure>

Open the navigation menu and select **Tenants** under **Identity & Access**.

1. **Platform administration** in the scope button confirms that you are working on the deployment. Inside a tenant, the page says **This page belongs to Platform administration** instead.
2. **Search tenants** finds a tenant by name, slug or status.
3. **Create tenant** opens the sheet that creates one.
4. **Status** shows whether people of the tenant can sign in: **Active**, **Suspended** or **Archived**.

Select a tenant to open its sheet with its name, slug, status and attributes.

## Create the tenant

<figure><picture><source srcset="../.gitbook/assets/platform-access-create-tenant-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-create-tenant.webp" alt="The Create tenant sheet with the tenant name, its slug and its starting status"></picture><figcaption><p>Create a tenant</p></figcaption></figure>

1. **Name** is how the tenant appears in the scope menu and across the Console, up to 160 characters.
2. **Slug** is a short unique name made of lowercase letters, numbers and dashes, for example `research-division`. It cannot be changed later.
3. **Status** is **Active** to let its people sign in at once, or **Suspended** to prepare the tenant first.
4. **Create tenant** creates it. A banner confirms it, and the list shows the new tenant.

A new tenant has no users and no hosts yet. Choose it in the scope menu, then add its users and identity providers. See [Add a user](../identity/add-a-user.md) and [Configure OIDC single sign-on](../identity/configure-oidc.md).

{% hint style="info" %}
To retire a tenant for good, offboard it. A tenant is never archived by changing its status. See [Offboard and delete a tenant](offboard-a-tenant.md).
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enter a name and a lowercase, dash-separated slug of up to 160 characters each.** | The name or the slug is missing, too long, or the slug has other characters. | Use only lowercase letters, numbers and single dashes in the slug. |
| A message that the slug is already taken | Another tenant already uses this slug. | Choose a different slug. |
| **This page belongs to Platform administration** | You are inside a tenant. | Choose **Platform administration** in the scope menu. |

## Next steps

- [Switch realm or platform scope](switch-scope.md)
- [Add a user](../identity/add-a-user.md)
- [Offboard and delete a tenant](offboard-a-tenant.md)
