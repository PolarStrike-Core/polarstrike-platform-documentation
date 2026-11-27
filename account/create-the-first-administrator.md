---
description: "Create the first administrator account on a new deployment, with a form or with a temporary credential."
tags: [Platform, Onboarding, Account]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create the first administrator

A new deployment has no accounts. The first time you open the Console, it shows **Set up PolarStrike** with the line "Create your first administrator account to get started." Once an administrator exists, onboarding closes for good.

## Before you begin

- A Control Plane whose database is ready. Until it is, the page shows **Account creation is unavailable until the database is ready.** See [Before you begin](../before-you-begin.md).
- A password that meets the password rules. See [Password rules](#password-rules).

## Create the administrator with the form

The form **Administrator account** appears when the deployment allows manual setup and no temporary administrator exists.

1. Open `/console` on the Control Plane origin.
2. Optional: in **Organization (tenant) name (optional)**, enter the name of your first tenant, up to 120 characters. Leave it blank to keep **Default Realm**.
3. Enter **Email**, **Username** and **Display name**.
4. Under **Account security**, enter **Password** and **Confirm password**.
5. Select **Create administrator**.

The Console opens the sign-in page. Sign in with the new account. See [Sign in to the Console](sign-in.md).

## Create a temporary administrator

Use a temporary credential when you set up the deployment for someone else.

1. Select **Generate temporary administrator**.
2. Under **Store this credential now**, copy the **Username** and **Temporary password**, and note **Expires**.
3. Select **Continue to sign in** and sign in with the temporary credential.
4. On **Change temporary password**, enter **Current temporary password**, **New password** and **Confirm new password**, then select **Change password and complete onboarding**.

{% hint style="warning" %}
The temporary password is shown once. If you lose it, the page shows "A temporary administrator for {username} already exists. Its password cannot be displayed again." Sign in before it expires.
{% endhint %}

When onboarding completes, the page shows **Onboarding complete** with "The temporary credential is disabled and normal console access is available." Select **Open workspace**.

## Password rules

The password needs 12 to 256 characters, an uppercase letter, a lowercase letter, a number and a symbol or space. Common passwords are refused. The tenant Security Policy can raise the minimum length. See [Set the tenant Security Policy](../administration/set-the-security-policy.md).

## Errors

| Code | Meaning |
| --- | --- |
| `FIRST_ADMIN_ALREADY_EXISTS` | An administrator was already created. Sign in instead. |
| `TEMPORARY_ADMIN_ALREADY_SHOWN` | The temporary credential was generated before and cannot be shown again. |
| `TEMPORARY_ADMIN_INVALID` | The temporary credential is wrong or no longer usable. |
| `ONBOARDING_COMPLETED` | Onboarding is already complete. |
| `ONBOARDING_DISABLED` | The deployment does not allow onboarding from the Console. |

## Next steps

- [Set up multi-factor authentication](set-up-mfa.md)
- [Configure email delivery](../administration/configure-smtp.md)
- [Getting started](../getting-started.md)
