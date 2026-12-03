---
description: "Set the tenant Security Policy: MFA requirements and methods, session lifetime, lockout, password rules and allowed sign-in methods."
tags: [Platform, Administration, Security Policy, MFA]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Set the tenant Security Policy

The tenant Security Policy decides how people in the tenant sign in: which MFA methods they may use and whether MFA is required, how long sessions last, when accounts lock, and which password rules apply. It is the **Tenant security policy** block in **Management** > **Configuration** > **Operations**.

## Before you begin

- The tenant selected in the scope selector. See [Switch realm or platform scope](../realms/switch-scope.md).
- `settings:read` to view the policy and `settings:security:manage` to save it. See [Permissions](../reference/permissions.md).
- An enrolled MFA method on your own account, because saving can require a fresh identity check. See [Set up multi-factor authentication](../account/set-up-mfa.md).
- For email codes, a verified SMTP relay. See [Configure email delivery](configure-smtp.md).

## Change the policy

1. Open **Management** > **Configuration** and go to **Operations** > **Tenant security policy**.
2. Set the fields below.
3. Select **Save changes** in the controls above the page. The Console shows **Security policy saved.**

| Group | Field | Range or effect |
| --- | --- | --- |
| MFA | **Require it of administrators** | Administrators must enroll a factor |
| MFA | **Require it of everyone** | Every user must enroll a factor |
| MFA | **Passkey**, **Authenticator app**, **Email code** | The methods users may use. Keep at least one on. |
| MFA | **Recovery codes** | Users may generate and use recovery codes |
| MFA | **Require a passkey** | Everyone must hold a passkey and use it. Codes no longer complete a sign-in. |
| Sessions | **Session duration minutes** | 1 to 525600 |
| Sessions | **Idle timeout minutes** | 0 to 525600. 0 turns off only the tenant limit. |
| Sessions | **Failed login threshold** | 1 to 1000 |
| Sessions | **Lockout duration minutes** | 1 to 10080 |
| Password policy | **Minimum length** | 12 to 256 |
| Password policy | **Expiration days (0 disables)** | Up to 3650 |
| Password policy | **Previous passwords protected from reuse** | Up to 100 |
| Password policy | **Check known breached passwords online** | An outage of the breach service does not block changes |
| Login methods | **Password**, **OpenID Connect**, **LDAP** | Keep at least one on |
| Login methods | **Passkey alone** | A passkey signs in without a password. Off, it is only the second step. |

Each group also shows the saved effective values after the deployment's limits apply. A tenant can only make the policy stricter than the deployment baseline.

{% hint style="danger" %}
Turning off an MFA method or recovery codes signs the tenant's existing sessions out, so users authenticate under the new policy.
{% endhint %}

## Require a passkey

Use a passkey in your own session first: the Control Plane refuses otherwise (`PASSKEY_SESSION_REQUIRED`), because you would lock yourself out. Once it is on:

- A user without a passkey reaches only their account until they add one.
- A user with one is asked for it, also after single sign-on.
- API keys and service accounts are not affected.

If passkeys stop working for a whole deployment, for example because its host name changed, correct the `[passkeys]` section of the Control Plane configuration file and restart. Changing `rp_id` orphans every registered passkey.

## Rules that always apply

Passwords always require uppercase, lowercase, a number and a symbol. Temporary passwords must be changed at sign-in. Remembering a device never bypasses MFA. These protections cannot be turned off.

## Errors

| Code | Meaning |
| --- | --- |
| `SECURITY_POLICY_001` | Every sign-in method is turned off. Keep at least one. |
| `SECURITY_POLICY_CONFLICT` | The policy changed after you opened it. Select **Show the saved policy** and review it. |
| `PASSKEYS_NOT_CONFIGURED` | **Require a passkey** is on, but the Console is not served at an address passkeys work at. |
| `PASSKEY_SESSION_REQUIRED` | Use a passkey in this session, then save again. |
| `SMTP_CONFIG_001` | **Email code** is on but no working mailer is configured. |
| `SECURITY_POLICY_SESSION_INVALID`, `SECURITY_POLICY_MFA_INVALID`, `SECURITY_POLICY_CREDENTIAL_INVALID`, `SECURITY_POLICY_LOGIN_INVALID` | A field is out of range. |
| `STEP_UP_REQUIRED` | Verify your identity, then save again. |

## Next steps

- [Set up multi-factor authentication](../account/set-up-mfa.md)
- [Configure OIDC single sign-on](../identity/configure-oidc.md)
- [Change Control Plane configuration](change-configuration.md)
