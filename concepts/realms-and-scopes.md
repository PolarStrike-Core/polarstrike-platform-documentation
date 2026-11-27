---
description: "Understand realms, the platform scope, roles and permissions, and how they decide what you see and change in the Console."
tags: [Platform, Realms, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Realms and scopes

A realm is a security boundary for identities and their data. The **Tenants** page calls a realm a tenant: both words name the same thing. Users, groups, roles, Nodes, Indexers and product data belong to one realm, and the database isolates each realm's rows from every other realm.

<figure><picture><source srcset="../.gitbook/assets/platform-scopes-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-scopes.svg" alt="The platform scope sits above root tenants. A root tenant can hold child tenants. The scope selector switches between the sign-in scope, Platform and each realm where you hold a role."></picture><figcaption><p>The platform scope, root tenants and child tenants.</p></figcaption></figure>

## Scopes

Every request the Console sends carries a scope:

| Scope | What it reaches | Who can select it |
| --- | --- | --- |
| A realm | The users, infrastructure and product data of that realm | Anyone with a live role binding in the realm |
| Platform | Deployment-wide administration: configuration, license documents, root tenants, tenant offboarding and deletion | Users who hold platform roles |

Your sign-in scope is the realm you signed in to. The scope selector in the top bar switches scope for the current browser tab and reloads the page. See [Switch realm or platform scope](../realms/switch-scope.md).

Two error codes tell you that an operation needs the other scope:

| Code | Console message |
| --- | --- |
| `PLATFORM_SCOPE_REQUIRED` | This is platform administration. Switch to the platform scope to use it. Your session is still active. |
| `REQUEST_REALM_REQUIRED` | Select a tenant to use this operation. Your session is still active. |

## Tenant hierarchy

At platform scope you create root tenants. From inside a tenant you create child tenants beneath it. A tenant has a status: `active`, `suspended` or `archived`. Users of a suspended or archived tenant cannot sign in. See [Create a tenant](../realms/create-a-tenant.md) and [Offboard and delete a tenant](../realms/offboard-a-tenant.md).

## Permissions and roles

A permission names one action on one resource, written `resource:action`, such as `users:read`, `nodes:manage` or `integrations:oidc:manage`. Each permission has a domain and a risk level. **Management** > **Permissions** lists the whole catalog and the API routes each permission governs.

A role bundles permissions. Built-in roles such as `super_admin`, `realm_owner`, `security_admin`, `security_analyst` and `auditor` are managed by the platform and cannot be edited. Custom roles are yours. You grant a role to a user or a group through a role binding. A user's effective permissions are the union of the roles bound directly and the roles inherited from groups. See [Create a custom role](../identity/create-a-role.md) and [Assign a role](../identity/assign-a-role.md).

You cannot grant a permission that you do not hold yourself. The Control Plane refuses such a change with `PRIVILEGE_ESCALATION_DENIED`, and the Console shows **The service refused this grant**.

## Fresh identity checks

Some sensitive actions, such as saving the Security Policy or deleting a tenant, can require a fresh identity check when step-up is enabled on the deployment. The Control Plane answers `STEP_UP_REQUIRED`, and the Console opens **Verify your identity**. Verify with an enrolled method, then submit the action again.

## Related

- [Switch realm or platform scope](../realms/switch-scope.md)
- [Permissions](../reference/permissions.md)
- [Assign a role](../identity/assign-a-role.md)
