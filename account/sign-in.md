---
description: "Sign in to the Console with a password, a directory account, a passkey or single sign-on, complete the second step, and sign out."
tags: [Platform, Sign-in, MFA]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Sign in to the Console

Open the address of your Control Plane in a browser. The sign-in page, **Sign in to PolarStrike**, offers every way in that your deployment allows: a password, a directory account, a passkey and single sign-on.

## Before you begin

- A Console account, created by an administrator, provisioned by your identity provider, or created the first time you sign in with single sign-on. See [Add a user](../identity/add-a-user.md).
- For single sign-on, an OIDC provider shown on the sign-in page. See [Configure OIDC single sign-on](../identity/configure-oidc.md).
- For a directory account, an LDAP provider that allows directory sign-in. See [Connect an LDAP directory](../identity/connect-ldap.md).

## Sign in with a password or a directory account

<figure><picture><source srcset="../.gitbook/assets/platform-access-sign-in-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-sign-in.webp" alt="The sign-in page with the password sign in form and the directory sign in form"></picture><figcaption><p>Sign in with a password or a directory account</p></figcaption></figure>

1. **Email or username** takes the email address or username of your Console account.
2. **Password** takes its password. The eye icon shows what you typed.
3. **Sign in** signs you in with them.
4. **Directory** chooses the directory your company account lives in, under **Directory sign in**. Then enter your **Directory username** and **Directory password**.
5. **Sign in with directory** signs you in with your directory account.

**Password sign in** is hidden when your tenant allows only single sign-on, and **Directory sign in** appears only when a directory allows it.

## Sign in with a passkey or single sign-on

<figure><picture><source srcset="../.gitbook/assets/platform-access-sign-in-other-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-sign-in-other.webp" alt="The lower part of the sign-in page with Sign in with a passkey, two Continue with buttons for single sign-on and Forgot your password?"></picture><figcaption><p>Other ways in</p></figcaption></figure>

1. **Sign in with a passkey** signs you in with your device's fingerprint, face, screen lock or a security key, with no password and no second step. On an address where passkeys cannot work, the page names the address to open instead.
2. **Continue with** followed by a provider's name sends you to your company's sign-in page. The Console opens when it sends you back.
3. **Forgot your password?** starts a password reset by email. It appears only when email delivery works. See [Reset a forgotten password](reset-a-forgotten-password.md).

## Complete the second step

When your account has a second sign-in method, **Verify your identity** opens after your password.

- With a passkey, select **Use your passkey** and follow your browser.
- With a code, choose **Authenticator app**, **Email code** or **Recovery code**, enter the code and select **Verify**. For an email code, select **Send code** first.

## Where the Console opens

After you sign in, the Console opens the page you were trying to reach. Otherwise it opens your landing page, or the first product you may use. If your password is temporary or has expired, it first asks you to choose a new one.

To sign out, open the user menu and select **Logout**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You were signed out after a period of inactivity. Sign in again to continue.** | Your session was idle for longer than your tenant allows. | Sign in again. |
| **Your session expired. Sign in again to continue.** | Your session reached its maximum length. | Sign in again. |
| **The username or password is incorrect.** | The account does not exist, or the password is wrong. The page does not say which. | Check both, or reset your password. |
| **The directory username or password is incorrect.** | The directory refused your directory account. | Check the **Directory** you chose and your directory password. |
| **Too many failed sign-in attempts. Wait a few minutes before trying again.** | Several failed attempts in a short time locked the account for a while. | Wait for the lockout to end, or ask an administrator to clear it. See [Manage a user account](../identity/manage-a-user.md). |
| **Password sign-in is turned off for your organization. Use single sign-on or directory sign-in.** | Your tenant allows only single sign-on or directory sign-in. | Use **Continue with** or **Sign in with directory**. |
| No **Forgot your password?** link | Email delivery is not set up or not working, or password sign-in is turned off. | Ask an administrator to reset your password. |

## Next steps

- [Set up multi-factor authentication](set-up-mfa.md)
- [Reset a forgotten password](reset-a-forgotten-password.md)
- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
