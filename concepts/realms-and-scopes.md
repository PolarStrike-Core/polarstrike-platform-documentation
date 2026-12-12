---
description: "Understand tenants, Platform administration, roles and permissions, and how they decide what you see and change in the Console."
tags: [Platform, Realms, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-08"
---

# Realms and scopes

A tenant keeps one organization's people and data apart from every other tenant on the deployment. The Console also calls a tenant a realm: both words name the same thing. Users, groups, roles, API keys, Nodes, Indexers and product data all belong to one tenant, and no tenant ever sees another tenant's records.

Above the tenants sits **Platform administration**, where platform administrators run the deployment itself. Where you work at a given moment, one tenant or Platform administration, is your scope.

## Where your scope shows

<figure><picture><source srcset="../.gitbook/assets/platform-access-scope-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-scope-menu.webp" alt="The scope menu open with a search box, Platform administration and Platform space under Administration, and the tenants under Tenants with the current one checked"></picture><figcaption><p>The scope menu</p></figcaption></figure>

1. **Find a tenant or platform** filters the list as you type.
2. **Platform administration** manages the deployment and its tenants. Only people with the **Platform administrator** role see it.
3. **Platform space** opens Atlas on the Control Plane's own Telemetry, which no tenant sees.
4. **Tenants** lists every tenant where you hold a role.
5. **The check mark** shows the scope you are in now.

The scope menu changes the scope of the current browser tab only, so two tabs can work in two tenants at once. See [Switch realm or platform scope](../realms/switch-scope.md).

## What each scope reaches

| Scope | What you manage there | Who can choose it |
| --- | --- | --- |
| A tenant | Its users, groups, roles, identity providers, API keys, service accounts, Nodes, Indexers and product data | Anyone who holds a role in that tenant |
| **Platform administration** | The deployment: configuration, the License, email delivery, software updates, high availability, and creating, offboarding and deleting tenants | People who hold a platform role |

Each scope shows its own pages. Inside a tenant, the deployment's pages are hidden, and Platform administration holds no products. Opening a deployment page from inside a tenant shows **This page belongs to Platform administration** instead of the page.

## Tenant status

A tenant is **Active**, **Suspended** or **Archived**. People of a suspended or archived tenant cannot sign in, and the scope menu shows such a tenant greyed out with its status. Offboarding archives a tenant. See [Create a tenant](../realms/create-a-tenant.md) and [Offboard and delete a tenant](../realms/offboard-a-tenant.md).

## Roles and permissions

A permission allows one action in one area, for example reading users or managing Nodes. Each permission has a domain and a risk level. **Identity & Access**, **Permissions** lists every permission. See [See who has access](../identity/access-overview.md).

A role bundles permissions. The deployment comes with four built-in roles: **Platform administrator**, **Realm administrator**, **Security engineer** and **Security analyst**. Built-in roles cannot be edited. You can build custom roles of your own. You give a role to a user or to a group, and what a person may do is everything their own roles and their groups' roles allow together. See [Create a custom role](../identity/create-a-role.md) and [Assign a role](../identity/assign-a-role.md).

You can never give a permission that you do not hold yourself.

## Who can do what

| Action | Who can do it |
| --- | --- |
| Work inside a tenant | Anyone with a role in that tenant |
| Open **Platform administration** | People with the **Platform administrator** role |
| Create, offboard or delete a tenant | People with the **Platform administrator** role |
| Create roles and assign them | People whose role lets them manage roles, for example the **Realm administrator** |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This is platform administration. Switch to the platform scope to use it. Your session is still active.** | The action changes the deployment, and you are inside a tenant. | Choose **Platform administration** in the scope menu, then try again. |
| **Select a tenant to use this operation. Your session is still active.** | The action belongs to one tenant, and you are in Platform administration. | Choose the tenant in the scope menu, then try again. |
| **You cannot grant roles or permissions you do not hold yourself.** | You tried to give a permission or role that goes beyond your own. | Ask someone who holds that access to grant it. |
| **Verify your identity** | The action needs a fresh proof that it is you. | Confirm with your password, passkey or authenticator app, then submit the action again. |

## Next steps

- [Switch realm or platform scope](../realms/switch-scope.md)
- [Create a tenant](../realms/create-a-tenant.md)
- [Permissions](../reference/permissions.md)
