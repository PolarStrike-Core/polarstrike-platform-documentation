---
description: "Request a password reset link by email and choose a new password for your Console account."
tags: [Platform, Account, Password]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Reset a forgotten password

When you no longer know your password, the sign-in page can email you a link to choose a new one. This works for accounts with a Console password. Accounts that sign in through single sign-on or a directory reset their password with that provider.

## Before you begin

- A Console account with a verified primary email address. The link goes only to that address. See [Manage your profile and preferences](manage-your-profile.md).
- Working email delivery on the deployment. Without it, **Forgot your password?** does not appear on the sign-in page. See [Configure email delivery](../administration/configure-smtp.md).

## Request a reset link

<figure><picture><source srcset="../.gitbook/assets/platform-access-forgot-password-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-forgot-password.webp" alt="The Forgot your password? page with the email or username field, Send reset link and Back to sign in"></picture><figcaption><p>Request a reset link</p></figcaption></figure>

On the sign-in page, select **Forgot your password?**

1. **Email or username** takes the email address or username of your account.
2. **Send reset link** emails a link to the address of that account.
3. **Back to sign in** returns to the sign-in page without sending anything.

The page then says **Check your email**, whether or not an account matches what you typed. The link works for 30 minutes and only once.

## Choose a new password

<figure><picture><source srcset="../.gitbook/assets/platform-access-reset-password-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-reset-password.webp" alt="The Choose a new password page with the new password and confirmation fields, the password rules and Reset password"></picture><figcaption><p>Choose a new password</p></figcaption></figure>

Open the link in the email. The Console opens **Choose a new password**.

1. **New password** takes your new password.
2. **Confirm new password** takes it again.
3. **The rules** tick off as you type: at least 12 characters, at most 256, an uppercase letter, a lowercase letter, a number and a symbol or space. Your tenant can add rules of its own.
4. **Reset password** saves it.

The page says **Password updated**, and every session of your account is signed out. Select **Go to sign in** and sign in with the new password.

{% hint style="info" %}
Signed in and still know your password? Change it in your account instead. See [Change your password](manage-your-profile.md#change-your-password).
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| No **Forgot your password?** link | Email delivery is not set up or not working, or password sign-in is turned off. | Ask an administrator to reset your password. |
| No email arrives | No account matches what you typed, the account has no verified primary email address, or it signs in through single sign-on or a directory. | Check your spam folder, then ask an administrator. |
| **A password reset was requested recently. Wait 15 minutes before sending another link.** | Three links were requested within 15 minutes. | Use the link you already received, or wait 15 minutes. |
| **Reset link expired** | The link is older than 30 minutes or was already used. | Select **Request a new link**. |
| **That password was used recently or appears in a known breach corpus. Choose a different one.** | The password is one you used before or a known leaked password. | Choose a different password. |
| **Password reset not confirmed** | The answer from the Control Plane did not arrive. Your password may already have changed. | Try to sign in with the new password. If that fails, select **Request a new reset link**. |

## Next steps

- [Sign in to the Console](sign-in.md)
- [Set up multi-factor authentication](set-up-mfa.md)
- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
