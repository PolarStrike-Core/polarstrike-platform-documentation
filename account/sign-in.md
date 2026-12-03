---
description: "Sign in to the Console with a password, a passkey, single sign-on or a directory account, complete the second factor, and sign out."
tags: [Platform, Sign-in, MFA]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Sign in to the Console

The sign-in page, **Sign in to PolarStrike**, offers each method your deployment allows: single sign-on buttons, **Password sign in**, **Sign in with a passkey** and **Directory sign in**.

## Before you begin

- A Console account, created by an administrator, provisioned by SCIM, or created on first sign-in through an identity provider. See [Add a user](../identity/add-a-user.md).
- For single sign-on, an enabled OIDC provider that is displayed on the login page. See [Configure OIDC single sign-on](../identity/configure-oidc.md).
- For directory sign-in, an LDAP provider with directory sign-in allowed. See [Connect an LDAP directory](../identity/connect-ldap.md).

## Sign in

{% tabs %}
{% tab title="Password" %}
1. Open `/console`.
2. Under **Password sign in**, enter **Email or username** and **Password**.
3. Select **Sign in**.
{% endtab %}
{% tab title="Passkey" %}
1. Open `/console` at the address passkeys work at. On another address, the page names it.
2. Select **Sign in with a passkey**.
3. Follow your browser. The passkey says who is signing in, and no second step follows.
{% endtab %}
{% tab title="Single sign-on" %}
1. Open `/console`.
2. Select **Continue with {provider name}**. The default provider has the primary button style.
3. Authenticate at your identity provider. The Console opens when it returns.
{% endtab %}
{% tab title="Directory" %}
1. Open `/console`.
2. Under **Directory sign in**, choose the **Directory**.
3. Enter **Directory username** and **Directory password**.
4. Select **Sign in with directory**.
{% endtab %}
{% endtabs %}

A tenant can keep passkeys as the second step only. **Sign in with a passkey** then shows `PASSKEY_SIGN_IN_DISABLED`. **Password sign in** is hidden when the tenant Security Policy turns off local sign-in. **Forgot your password?** appears only when a verified SMTP relay exists.

## Complete the second factor

When your account has a second factor, the Console opens **Verify your identity**.

With a passkey, select **Use your passkey** and follow your browser. With a code:

1. Choose **Authenticator app**, **Email code** or **Recovery code**. Only the methods your account and policy allow appear.
2. For **Email code**, select **Send code**. With several sign-in addresses, choose one under **Send the code to:**.
3. Enter the code in **Verification code**, or the backup code in **Backup code**.
4. Select **Verify**.

An authenticator challenge lasts 5 minutes and an email code 10 minutes. Each challenge allows 5 attempts. You can request 5 email codes in 15 minutes.

## Where the Console opens

After sign-in, the Console opens the page you were trying to reach. Otherwise it opens your last product, then the first licensed product, then **Management**. If your password is temporary or expired, it first opens **Change temporary password**.

## Sessions and sign-out

A session ends after 30 minutes of inactivity by default and after 24 hours at most. The tenant Security Policy can shorten both. The sign-in page then shows **You were signed out after a period of inactivity.** or **Your session expired.** You can hold at most 10 sessions. A new sign-in revokes the oldest.

To sign out, open the user menu and select **Logout**.

## Lockout

Five failed attempts within 15 minutes lock the account. The tenant Security Policy sets the threshold and the lockout duration. The Console shows **Too many sign-in attempts**. An administrator can clear the lockout early. See [Manage a user account](../identity/manage-a-user.md).

## Next steps

- [Set up multi-factor authentication](set-up-mfa.md)
- [Reset a forgotten password](reset-a-forgotten-password.md)
- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
