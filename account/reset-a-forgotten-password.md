---
description: "Request a password reset link by email and choose a new password for your local account."
tags: [Platform, Account, Password]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Reset a forgotten password

A local account can reset its password with a link sent by email. Accounts that sign in through OIDC, SAML or LDAP reset their password at the identity provider.

## Before you begin

- A local account with a verified email address. See [Manage your profile and preferences](manage-your-profile.md).
- A verified SMTP relay on the deployment. Without one, **Forgot your password?** does not appear. See [Configure email delivery](../administration/configure-smtp.md).

## Request a reset link

1. On the sign-in page, select **Forgot your password?**
2. Enter **Email or username**.
3. Select **Send reset link**.

The Console shows **Check your email** whether or not an account matches. The link expires in 30 minutes. You can request 3 links in 15 minutes. A fourth request shows "A password reset was requested recently. Wait 15 minutes before sending another link."

## Choose a new password

1. Open the link from the email. The Console shows **Choose a new password**.
2. Enter **New password** and **Confirm new password**. The checklist shows each rule as you type.
3. Select **Reset password**.

The Console shows **Password updated**. Every active session of the account is signed out. Select **Go to sign in**.

{% hint style="info" %}
Signed in already and know your password? Change it in **Account** > **Security** > **Password** instead. See [Set up multi-factor authentication](set-up-mfa.md).
{% endhint %}

## If the reset fails

| Screen or code | Meaning | What to do |
| --- | --- | --- |
| **Reset link expired** (`AUTH_PASSWORD_004`) | The link is invalid or older than 30 minutes. | Select **Request a new link**. |
| **Password reset not confirmed** | The response did not arrive. The password may have changed. | Try to sign in with the new password, then request a new link. |
| `AUTH_PASSWORD_REUSED` | The password is current, in your password history or in a breach list. | Choose a different password. |

## Next steps

- [Sign in to the Console](sign-in.md)
- [Set up multi-factor authentication](set-up-mfa.md)
- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
