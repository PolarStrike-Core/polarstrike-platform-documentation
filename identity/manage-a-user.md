---
description: "Open a user's page to edit the profile, reset the password or MFA, unlock the account, sign out their sessions, change groups, and disable or delete the user."
tags: [Platform, Identity, Users]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Manage a user account

Every action on one person's account is on their user page. Open it from **Users**, under **Identity & Access** in the navigation menu. **User sections**, at the side, jumps to **Profile**, **Access**, **Emails**, **Security**, **MFA**, **Sessions**, **Audit** and **Danger zone**.

| You want to | Read |
| --- | --- |
| Read the account and change its profile | [Open the user](#open-the-user) |
| Give the person a new password, or let them in again | [Reset sign-in](#reset-sign-in) |
| Change their groups | [Change group memberships](#change-group-memberships) |
| Stop their access | [Disable or delete the user](#disable-or-delete-the-user) |
| See what they did | [Review the user's activity](#review-the-users-activity) |

## Before you begin

- The tenant the person belongs to, chosen in the scope switcher. See [Switch realm or platform scope](../realms/switch-scope.md).

You cannot disable or delete your own account. Manage your own password, MFA and sessions from your account. See [Manage your profile](../account/manage-your-profile.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open a user | `users:read` |
| Edit the profile or change groups | `users:update` |
| Reset the password or MFA, unlock the account, sign out every session, or enable the user | `users:create` |
| Sign out selected sessions or delete the user | `users:delete` |
| Disable the user | `users:disable` |

## Open the user

<figure><picture><source srcset="../.gitbook/assets/platform-access-user-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-user-detail.webp" alt="A user page with Edit profile and Disable user, the permission, session and last sign-in facts, the user's sections and the profile"></picture><figcaption><p>A user</p></figcaption></figure>

In **Users**, select the person.

1. **Edit profile** changes the **Email**, **Username**, **Display name**, **First name** and **Last name**. Select **Save changes**.
2. **Disable user** blocks the person from signing in. See [Disable or delete the user](#disable-or-delete-the-user).
3. **Permissions** counts what the person's roles grant, directly and through groups.
4. **Active sessions** counts where the person is signed in now.
5. **Last login** is when the person last signed in, or **Never**.

The header also shows the person's email and how they sign in. Lower in **Profile**, **Login lockout until** shows when a sign-in lockout ends, after too many failed attempts, and **Password change required** says whether the person must choose a new password at the next sign-in.

## Reset sign-in

<figure><picture><source srcset="../.gitbook/assets/platform-access-user-security-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-user-security.webp" alt="The Security, MFA and Sessions parts of a user page with Reset password, Force password change, Unlock account, Reset all MFA and Revoke all"></picture><figcaption><p>Reset a user's sign-in</p></figcaption></figure>

Select **Security** in **User sections**.

1. **Reset password** replaces the password with a temporary one. Confirm with **Generate password**, then copy the value under **Temporary password: shown once. Share it securely with the user.** The person must change it at the next sign-in.
2. **Force password change** makes the person choose a new password at the next sign-in. It applies at once.
3. **Unlock account** ends a sign-in lockout at once.
4. **Reset all MFA** removes every passkey, authenticator app, email code and recovery code of the person. Confirm with **Reset MFA**. The person sets up a new method at the next sign-in if your Security Policy requires one. The button shows only when the person has a method.
5. **Revoke all** signs the person out everywhere. Confirm with **Revoke all**. To sign out only some sessions, tick them and select **Revoke selected**.

A person who signs in through single sign-on or a directory has no password here: change it in their identity provider.

{% hint style="warning" %}
Share a temporary password through a separate, trusted channel. It disappears from the page once you leave it.
{% endhint %}

## Change group memberships

1. Select **Access** in **User sections**.
2. Under **Groups**, tick or clear the groups.
3. Select **Save memberships**.

Memberships that a directory or SCIM manages stay with their provider. The **Roles** listed under **Access** are read-only here: give a role from the role's page. See [Assign a role](assign-a-role.md). For an account that SCIM manages, **Authentication bindings** under **Access** lets it sign in through single sign-on. See [Provision users with SCIM](provision-with-scim.md).

## Disable or delete the user

- **Disable user** stops the person from signing in at once. Confirm with **Disable**. **Enable user** lets them in again.
- **Delete user**, under **Danger zone**, deletes the person with their role assignments, sessions and API keys. Confirm with **Delete user**.

{% hint style="danger" %}
Deleting a user cannot be undone. Disable the account instead when you may need it again, or while an investigation is open.
{% endhint %}

## Review the user's activity

Select **Audit** in **User sections**, then **View audit trail**. The audit trail opens with the actions this person took. See [Review the audit trail](../administration/review-the-audit-trail.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Disable user** or **Delete user** is greyed out | It is your own account, or you lack the permission. Point at the button to read why. | Ask another administrator. |
| **Memberships changed while you were editing.** | Someone else changed the person's groups first. | Select **Show the current memberships**, then make your change again. |
| **User not found** | The person was deleted, or belongs to another tenant. | Select **Back to users**, or switch tenant. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Run an access review](run-an-access-review.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
