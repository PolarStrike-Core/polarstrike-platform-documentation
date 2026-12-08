---
description: "Add a passkey, an authenticator app or an email code as a second sign-in step, keep recovery codes, and remove a method."
tags: [Platform, MFA, Account]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Set up multi-factor authentication

A second sign-in step stops a stolen password alone from signing in. The Console accepts a passkey, an authenticator app, a one-time code sent to a verified email address, and recovery codes for when none of those is at hand. You manage them in the **Sign-in methods** section of your account.

| You want to | Read |
| --- | --- |
| See which methods protect your account | [Read your sign-in methods](#read-your-sign-in-methods) |
| Add a passkey, an app or an email code | [Add a method](#add-a-method) |
| Add an authenticator app step by step | [Add an authenticator app](#add-an-authenticator-app) |
| Get a new set of recovery codes | [Keep recovery codes](#keep-recovery-codes) |
| Stop using a method | [Remove a method](#remove-a-method) |

## Before you begin

- A signed-in Console session. See [Sign in to the Console](sign-in.md).
- For email codes, a verified email address in your profile and working email delivery. See [Manage your profile and preferences](manage-your-profile.md) and [Configure email delivery](../administration/configure-smtp.md).
- A tenant Security Policy that allows the method. See [Set the tenant Security Policy](../administration/set-the-security-policy.md).

## Read your sign-in methods

<figure><picture><source srcset="../.gitbook/assets/platform-access-sign-in-methods-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-sign-in-methods.webp" alt="The Sign-in methods section of the Account page with an authenticator app enrolled, Add method, and the recovery codes with Regenerate recovery codes"></picture><figcaption><p>Your sign-in methods</p></figcaption></figure>

Open the user menu, select **Account**, then **Sign-in methods** in the list of sections.

1. **Add method** adds a passkey, an authenticator app or an email code.
2. **Authenticator app** is one method your account already has. Each method has its own row.
3. **Disable authenticator app**, the bin icon in the row, removes that method.
4. **Regenerate recovery codes** replaces your recovery codes with a new set.
5. **Codes left** shows how many recovery codes you can still use.

When your account has no method yet, the list says that your password alone can sign in.

## Add a method

<figure><picture><source srcset="../.gitbook/assets/platform-access-add-method-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-add-method.webp" alt="The Add a sign-in method dialog offering a passkey or an authenticator app"></picture><figcaption><p>Add a sign-in method</p></figcaption></figure>

Select **Add method** to open **Add a sign-in method**. It offers only what your account and your tenant allow.

1. **Passkey** uses your device's fingerprint, face or screen lock, or a security key. Enter a **Passkey name**, select **Create passkey** and follow your browser. A passkey also confirms sensitive actions and can sign you in without a password.
2. **Authenticator app** uses six-digit codes from an app on your phone. See [Add an authenticator app](#add-an-authenticator-app).

Each verified email address of your profile is offered too. Choose one, enter the code the Console emails to it, and select **Use this email**.

{% hint style="info" %}
A browser ties a passkey to the name of the address you opened the Console at. When you open the Console at a bare IP address, the dialog names the address to open instead.
{% endhint %}

## Add an authenticator app

<figure><picture><source srcset="../.gitbook/assets/platform-access-totp-setup-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-totp-setup.webp" alt="The Set up authenticator app dialog with the QR code, the secret to copy, the six-digit code boxes and Verify and enable"></picture><figcaption><p>Set up an authenticator app</p></figcaption></figure>

In **Add a sign-in method**, choose **Authenticator app**. **Set up authenticator app** opens.

1. **The QR code** adds your account to the app. Scan it with your authenticator app.
2. **Copy secret** copies the same secret, for an app that cannot scan.
3. **Six-digit code** takes the code the app now shows.
4. **Verify and enable** turns the method on. The Console says **Authenticator app enabled**.

## Keep recovery codes

A recovery code signs you in once when you cannot use any other method.

1. Select **Regenerate recovery codes**.
2. Confirm it is you, then select **Regenerate**.
3. Select **Download** to save the codes. They are not shown again.

The new set replaces the old one: earlier codes stop working.

## Remove a method

Select the bin icon in the method's row, confirm it is you, then confirm the removal. Removing the authenticator app signs out your sessions.

{% hint style="warning" %}
You cannot remove your last method while a tenant you can reach requires a second sign-in step, or your last passkey while a passkey is required. Add another method first.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Multi-factor authentication is required** on every page but your account | Your tenant requires a second step and your account has none. | Add a method here, then open the page again. |
| **Your organization requires a passkey** | Your tenant requires a passkey and your account has none. | Add a passkey here. |
| **Add method** is greyed out | Your tenant's Security Policy allows no further method. Point at the button to read why. | Ask your administrator which methods are allowed. |
| **Regenerate recovery codes** is greyed out with **Your security policy does not allow recovery codes.** | Your tenant turned recovery codes off. | Use another method as your fallback. |

## Next steps

- [Review your sessions](review-your-sessions.md)
- [Manage your profile and preferences](manage-your-profile.md)
- [Set the tenant Security Policy](../administration/set-the-security-policy.md)
