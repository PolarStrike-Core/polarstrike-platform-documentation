---
description: "Create a non-human principal for automation, give it an owner and an expiration, and disable or delete it."
tags: [Platform, Identity, Service accounts]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a service account

A service account is a non-human principal for automation, integrations, Nodes and CI workflows. It has its own identity and role bindings, an accountable owner and an expiration. A service account holds no credentials of its own: workloads act as it through delegation, for example the LDAP synchronization of a provider.

## Before you begin

- `service_accounts:read` to open **Service Accounts**. Creating needs `service_accounts:create`, editing and enabling need `service_accounts:update`, disabling needs `service_accounts:disable`, and deleting needs `service_accounts:delete`. Controls you may not use are hidden. See [Permissions](../reference/permissions.md).
- The realm the account belongs to, selected in the scope selector. See [Switch realm or platform scope](../realms/switch-scope.md).

## Create the account

1. Open **Management** > **Service Accounts** and select **Create service account**.
2. Enter **Name** (up to 160 characters) and an optional **Description**.
3. Choose an **Owner**, a current user of the realm, or **No owner**.
4. Optional: set **Expiration** to a future date.
5. Select **Create**.

To grant the account access, assign it roles. See [Assign a role](assign-a-role.md).

## Change, disable or delete the account

Select the account row:

- **Edit profile and expiration** changes the name, description, **Accountable owner** and **Expiration**. Renewing an expired active account can resume its workloads.
- **Disable** makes delegated workloads reject the identity. **Enable** restores it.
- **Delete** removes the account and its role bindings. Detach its workloads first.

## Errors

| Code or message | Meaning |
| --- | --- |
| `CONFLICT` "a service account with this name already exists in this realm" | Choose another name. |
| `CONFLICT` "an expired service account cannot be enabled; update its expiration first" | Set a future expiration, then enable. |
| `CONFLICT` "service account is still referenced; detach its workloads before deletion, or disable it" | Detach the workloads, or disable the account instead. |
| `VALIDATION_001` "service account expiration must be in the future" | Choose a future date. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Connect an LDAP directory](connect-ldap.md)
- [Run an access review](run-an-access-review.md)
