---
description: "Add an authenticator app or an email code as a second factor, keep recovery codes, and change your password."
tags: [Platform, MFA, Account]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Set up multi-factor authentication

A second factor stops a stolen password alone from signing in. The Console supports an authenticator app (TOTP), one-time codes sent to a verified email address, and recovery codes. You manage them in **Account** > **Security**.

## Before you begin

- A signed-in Console session. See [Sign in to the Console](sign-in.md).
- For email codes, a verified email address on your profile and a verified SMTP relay. See [Manage your profile and preferences](manage-your-profile.md) and [Configure email delivery](../administration/configure-smtp.md).
- A tenant Security Policy that allows the method. See [Set the tenant Security Policy](../administration/set-the-security-policy.md).

## Add an authenticator app

1. Open the user menu and select **Account**. Go to **Security**.
2. Under **Multi-factor authentication**, select **Add MFA**.
3. In **Add a sign-in method**, choose **Authenticator app**.
4. In **Set up authenticator app**, scan the QR code with your authenticator app, or select **Copy secret** and enter it manually.
5. Enter the code from the app in **Six-digit code**.
6. Select **Verify and enable**.

The Console shows **Authenticator app enabled**.

## Add an email code

1. Under **Multi-factor authentication**, select **Add MFA**.
2. Choose one of your verified email addresses.
3. In **Use this email as a sign-in method**, enter the code the Console emailed you.
4. Select **Use this email**.

Confirming the change signs your sessions out. Sign in again with your updated methods.

## Keep recovery codes

The Security section shows **{n} recovery codes remaining**. To get a new set:

1. Select **Regenerate recovery codes**.
2. Verify your identity in the dialog, then select **Regenerate**.
3. Under "Recovery codes: store these securely, they won't be shown again.", select **Download** to save `recovery-codes.txt`.

You receive 10 codes of 12 characters. The previous codes stop working.

## Remove a method

To remove the authenticator app, select the icon button **Disable authenticator app** in its row, verify your identity in the dialog and select **Disable**. Your sessions are signed out. To stop using an email address, select **Remove {email} as a sign-in method** in its row, enter the emailed code and select **Stop using this email**.

{% hint style="warning" %}
You cannot turn off the authenticator app while any realm you can reach requires MFA. The Control Plane refuses with `AUTH_MFA_003`.
{% endhint %}

## Change your password

1. Under **Password**, enter **Current password**, **New password** and **Confirm new password**.
2. Select **Change password**.

The Console shows **Password changed**. An account without a local password shows "This account has no local password. Use your identity provider or an available password reset flow."

## When MFA is required

When the Security Policy requires MFA and your account has no factor, every page except your account shows **Multi-factor authentication is required** (`MFA_ENROLLMENT_REQUIRED`). Add a method here, then reload the page.

## Next steps

- [Review your sessions](review-your-sessions.md)
- [Manage your profile and preferences](manage-your-profile.md)
- [Set the tenant Security Policy](../administration/set-the-security-policy.md)
