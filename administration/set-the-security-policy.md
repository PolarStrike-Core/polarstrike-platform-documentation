---
description: "Set the tenant Security Policy: who needs a second sign-in step and which methods count, the allowed sign-in methods, session length, lockout and password rules."
tags: [Platform, Administration, Security Policy, MFA]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Set the tenant Security Policy

The tenant Security Policy decides how people sign in to a tenant: who needs a second step and what it can be, which sign-in methods are allowed, how long a session lasts, when an account locks, and which password rules apply. It is the **Security policy** section of **Tenant settings**.

## Before you begin

- The tenant selected in the scope menu. See [Realms and scopes](../concepts/realms-and-scopes.md).
- A second sign-in step on your own account, because saving can ask you to confirm who you are. See [Set up multi-factor authentication](../account/set-up-mfa.md).
- For email codes, a verified mail account that sends sign-in codes. See [Configure email delivery](configure-smtp.md).

## Change the policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-security-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-security-policy.webp" alt="The Security policy section of Tenant settings with who needs a second sign-in step, the methods it can be, and whether everyone needs a passkey"></picture><figcaption><p>The tenant Security Policy</p></figcaption></figure>

Open **Configuration** in the tenant and select **Security policy**.

1. **Two-step sign-in**: who needs a second step, and what it can be: **Passkey**, **Authenticator app** or **Email code**, and whether **Recovery codes** may be used for a lost device.
2. **Require it of administrators**: everyone who can manage the tenant needs a second step.
3. **Require it of everyone**: anyone who signs in to the tenant needs one.
4. **Require a passkey**: everyone signs in with a passkey, and codes no longer complete a sign-in. See [Require a passkey](#require-a-passkey).

Save with the **Save changes** bar. The Console shows **Security policy saved**. Each group shows the value **In effect** after the deployment's own limits apply: the deployment can make the policy stricter, never weaker.

The other groups:

| Group | Fields |
| --- | --- |
| **Sign-in methods** | **Password**, **Passkey alone** (signs in without a password), **OpenID Connect** and **LDAP**. At least one stays on. |
| **Sessions** | **Session length**: minutes before signing in again. **Idle timeout**: minutes without activity; 0 turns it off. |
| **Lockout** | **Failed sign-ins** before the account locks, and **Lockout**: minutes the account stays locked. |
| **Passwords** | **Minimum length**, **Expiry** in days (0 is never), **Remembered passwords** that cannot be used again, and **Check for breached passwords**, which looks a new password up online. |

{% hint style="danger" %}
Taking away a second-step method or recovery codes signs the tenant's people out, so that they sign in again under the new policy.
{% endhint %}

## Require a passkey

Sign in with a passkey yourself before you turn on **Require a passkey**, or the Console refuses the change so that you do not lock yourself out. Once it is on:

- A person without a passkey can only reach their account until they add one.
- A person with one is asked for it, also after single sign-on.
- API keys and service accounts are not affected.

## Rules that always apply

Passwords always need an uppercase letter, a lowercase letter, a number and a symbol. A temporary password must be changed at the next sign-in. Remembering a device never skips the second step. These rules cannot be turned off.

## Who can do what

| You want to | Permission |
| --- | --- |
| See the policy | `settings:read` |
| Change it | `settings:security:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Keep passkeys, an authenticator app or email codes allowed." | Every second-step method is off while the policy requires one. | Turn on at least one method. |
| "Allow passkeys before requiring one." | **Require a passkey** is on but **Passkey** is off. | Turn on **Passkey** first. |
| "The save was not confirmed" | The Console did not hear back from the Control Plane. | Select **Show the saved policy**, review it and change it again. |
| The Console asks you to confirm who you are | Changing the policy is a sensitive action. | Complete your second sign-in step, then save again. |
| **Email code** does not reach people | No verified mail account sends sign-in codes. | Choose **MFA codes** on a verified mail account. See [Configure email delivery](configure-smtp.md). |

## Next steps

- [Set up multi-factor authentication](../account/set-up-mfa.md)
- [Configure OIDC single sign-on](../identity/configure-oidc.md)
- [Change Control Plane configuration](change-configuration.md)
