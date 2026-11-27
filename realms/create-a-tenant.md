---
description: "Create a root tenant at platform scope or a child tenant inside the current tenant, and change its name or status."
tags: [Platform, Realms, Tenants]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a tenant

A tenant is a realm: a security boundary for identities and their access. **Management** > **Tenants** lists tenants and creates new ones. At platform scope the page lists root tenants. Inside a tenant it lists only the selected tenant.

## Before you begin

- `realms:read` to open **Tenants**, and `realms:create` to create a tenant. See [Permissions](../reference/permissions.md).
- The right scope: **Platform** for a root tenant, or the parent tenant for a child tenant. See [Switch realm or platform scope](switch-scope.md).

## Create the tenant

1. Open **Management** > **Tenants**.
2. Select **Add tenant**. Inside a tenant the button reads **Add child tenant**.
3. In **Create tenant**, enter:
   - **Name**, up to 160 characters.
   - **Slug**, lowercase letters, numbers and dashes, for example `soc-emea`.
   - **Status**, **Active** or **Suspended**.
4. Select **Create tenant**.

At platform scope the page shows **Tenant created**. Inside a tenant it shows **Child tenant created** with "The new tenant belongs to the current tenant. Select it from the realm switcher when access is available."

{% hint style="info" %}
A new tenant has no users. To work in it, grant yourself or a realm administrator a role there, then select it in the scope selector. See [Assign a role](../identity/assign-a-role.md).
{% endhint %}

## Edit the tenant

You can edit only the tenant you have currently selected, with `realms:update`.

1. Select the tenant row. The detail sheet shows **Name**, **Slug**, **Tenant ID**, **Status** and **Attributes**.
2. Select **Edit**.
3. Change **Name** or **Status** (**Active** or **Suspended**).
4. Select **Save changes**.

Users of a suspended tenant cannot sign in. To retire a tenant for good, offboard it. See [Offboard and delete a tenant](offboard-a-tenant.md).

## Errors

| Code or message | Meaning |
| --- | --- |
| `REALM_SLUG_TAKEN` | Another realm already uses this slug. Choose a different slug. |
| "Enter a name and a lowercase, dash-separated slug." | The name or slug is missing or malformed. |
| "Use the realm lifecycle action to retire a realm. Editable status is active or suspended." | Archiving happens only through offboarding. |
| `FORBIDDEN` | You tried to create a root tenant from inside a realm, or a child of a realm you have not selected. |

## Next steps

- [Switch realm or platform scope](switch-scope.md)
- [Add a user](../identity/add-a-user.md)
- [Offboard and delete a tenant](offboard-a-tenant.md)
