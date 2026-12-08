---
description: "Create a service account for automation, give it an owner and an expiration, and change, disable or delete it."
tags: [Platform, Identity, Service accounts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create a service account

A service account is an identity for automation rather than a person: an integration, a scheduled job or a deployment pipeline. It gets roles like a user does, and has an accountable owner and an expiration. It has no password and no key of its own: a workload acts as it, for example the scheduled synchronization of an LDAP directory.

## Before you begin

- The tenant the account belongs to, chosen in the scope switcher. See [Switch realm or platform scope](../realms/switch-scope.md).
- The person who will answer for the account. They must be a user of the tenant.

## Who can do what

| Action | Permission |
| --- | --- |
| Open **Service Accounts** | `service_accounts:read` |
| Create an account | `service_accounts:create` |
| Change an account, or enable it again | `service_accounts:update` |
| Disable an account | `service_accounts:disable` |
| Delete an account | `service_accounts:delete` |

Actions you may not use are not shown.

## Find your service accounts

<figure><picture><source srcset="../.gitbook/assets/platform-access-service-accounts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-service-accounts.webp" alt="The Service accounts list with search, Create service account, and each account with its description, owner, status, expiry"></picture><figcaption><p>Service accounts</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Service Accounts**.

1. **Search service accounts** finds an account by name.
2. **Create service account** adds a new one.
3. **Owner** is the person accountable for the account.
4. **Expires** is when the account stops working. **Never** means it does not expire.
5. **Select an account** to open its actions: edit the profile and expiration, **Disable** or **Enable** the account, or **Delete** it.

## Create the account

<figure><picture><source srcset="../.gitbook/assets/platform-access-create-service-account-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-create-service-account.webp" alt="The Create service account sheet with name, description, owner and expiration, and Create"></picture><figcaption><p>Create a service account</p></figcaption></figure>

Select **Create service account**.

1. **Name** says what the account does, up to 160 characters. It must be unique in the tenant.
2. **Description** says which workload uses it.
3. **Owner** is a user of the tenant who answers for the account, or **No owner**.
4. **Expiration** is when the account stops working. Leave it empty for an account that does not expire.
5. **Create** adds the account.

The account has no access yet. Give it a role, as you would to a user. See [Assign a role](assign-a-role.md).

## Change, disable or delete the account

Use the row actions in the list:

- **Edit profile and expiration** changes the name, the description, the **Accountable owner** and the **Expiration**, then select **Save account**. Setting a new expiration on an expired account lets its workloads run again.
- **Disable** makes every workload that acts as the account fail. Confirm with **Disable**. **Enable** brings it back.
- **Delete** removes the account and its role assignments. Confirm with **Delete**. Detach its workloads first: an account a workload still uses cannot be deleted.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enter a service-account name.** | **Name** is empty. | Enter a name. |
| **Choose a valid future expiration.** | **Expiration** is in the past. | Pick a later date, or leave it empty. |
| **This cannot be done in the current state** with **a service account with this name already exists in this realm** | Another account has that name. | Choose another name. |
| **This cannot be done in the current state** with **an expired service account cannot be enabled; update its expiration first** | The account expired. | Select **Edit profile and expiration**, set a later date, then **Enable**. |
| **This cannot be done in the current state** with **service account is still referenced; detach its workloads before deletion, or disable it** | A workload, such as an LDAP synchronization, still uses the account. | Change that workload first, or disable the account instead. |
| **Another change to a service account is still running.** | You started another action a moment ago. | Wait for it to finish. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Connect an LDAP directory](connect-ldap.md)
- [Run an access review](run-an-access-review.md)
