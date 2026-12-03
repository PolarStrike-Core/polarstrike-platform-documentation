---
description: "Reset a user's password or MFA, clear a sign-in lockout, revoke sessions, change group memberships, and disable or delete the user."
tags: [Platform, Identity, Users]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage a user account

The user detail page, opened from **Management** > **Users**, holds every administrative action on one account. Its sections are **Profile**, **Access**, **Emails**, **Security**, **MFA**, **Sessions**, **Audit** and **Danger zone**.

## Before you begin

- `users:read` to open the page. Resetting a password or MFA, clearing a lockout and revoking all sessions need `users:create`. Disabling needs `users:disable`, deleting needs `users:delete`, and changing groups needs `users:update`. See [Permissions](../reference/permissions.md).
- The user's realm selected in the scope selector. See [Switch realm or platform scope](../realms/switch-scope.md).

You cannot disable or delete your own account. Manage your own password, MFA and sessions from **Account**.

## Edit the profile

1. Select **Edit profile**.
2. Change **Email**, **Username**, **Display name**, **First name** or **Last name**.
3. Select **Save changes**.

## Reset the password

1. Under **Security**, select **Reset password**.
2. Confirm with **Generate password**.
3. Copy the value under "Temporary password: shown once. Share it securely with the user."

The user must change it at the next sign-in. A federated account has no local password to reset and returns `USER_EXTERNAL_IDENTITY_001`.

**Force password change** requires a new password at the next sign-in. The lockout button beside it clears a sign-in lockout. Both run at once, without confirmation.

## Reset MFA

1. Under **MFA**, select **Reset all MFA**. The button appears only when the user has a method.
2. Confirm with **Reset MFA**.

Every passkey, authenticator app, email code and recovery code is removed. The user must set up a new method to satisfy the MFA policy.

## Revoke sessions

Under **Sessions**, select **Revoke all**, or select rows and choose **Revoke selected**, then confirm with **Revoke {n}**.

## Change group memberships

1. Under **Access** > **Groups**, tick or clear **Local groups**.
2. Select **Save memberships**.

Directory memberships stay managed by their provider. The roles listed under **Access** are read-only here. Assign roles from the role's page. See [Assign a role](assign-a-role.md).

## Disable or delete the user

- **Disable user** blocks the user from authenticating. Confirm with **Disable**. **Enable user** restores access.
- **Delete user**, under **Danger zone**, permanently deletes the user with their role bindings, sessions and API keys. Confirm with **Delete user**.

{% hint style="warning" %}
Deleting a user cannot be undone. Disable the account instead when you may need it again.
{% endhint %}

## Review the user's activity

Under **Audit**, select **View audit trail**. Atlas Discover opens with the audit records whose `actor_id` is this user. See [Review the audit trail](../administration/review-the-audit-trail.md).

## Errors

| Code | Meaning |
| --- | --- |
| `VALIDATION_001` "the current user cannot disable itself" | You tried to disable or delete your own account. |
| `MEMBERSHIP_CHANGED` | Memberships changed while you were editing. Select **Reload** and review them. |
| `AUTH_PASSWORD_REUSED` | The new password is in the user's history or a breach list. |
| `STEP_UP_REQUIRED` | Verify your identity, then repeat the action. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Run an access review](run-an-access-review.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
