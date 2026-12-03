---
description: "Find the cause of a failed sign-in, a missing page or a refused action, from the message or code the Console shows."
tags: [Platform, Troubleshooting, Sign-in]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Troubleshoot sign-in and access

Find the message the Console shows, then follow the fix. Each code also appears in the error panel's identifier line.

## Sign-in

| Message or code | Cause | Fix |
| --- | --- | --- |
| "Sign-in failed - check your username and password." (`AUTH_LOGIN_003`) | The username or password is wrong. The same answer covers an unknown user. | Check both, or reset the password. See [Reset a forgotten password](../account/reset-a-forgotten-password.md). |
| **Too many sign-in attempts** (`AUTH_LOGIN_LOCKED`) | Failed attempts reached the lockout threshold. | Wait for the lockout duration, or ask an administrator to clear the lockout in the **Security** section of your user page. See [Manage a user account](../identity/manage-a-user.md). |
| "Another sign-in attempt is being checked for this account." (`AUTH_LOGIN_BUSY`) | Two sign-ins for one account ran at once. | Wait a moment and try again. |
| **Password sign in** is missing (`LOCAL_LOGIN_DISABLED`) | The Security Policy turns off local sign-in. | Use single sign-on or directory sign-in. |
| **Forgot your password?** is missing | No verified SMTP relay. | Configure and verify the relay. See [Configure email delivery](../administration/configure-smtp.md). |
| "That code is not valid, or has already been used." (`AUTH_MFA_002`) | The code is wrong, reused or expired. | Enter the current code, or use a recovery code. |
| **No second factor available** | Every method of the account is disabled by policy or unavailable. | Ask an administrator to select **Reset all MFA**. |
| **This account is suspended** (`REALM_SUSPENDED`) | The realm is suspended or archived. | Ask a platform administrator to reactivate the tenant. |
| **Change temporary password** opens after sign-in | The password is temporary, expired or must be changed. | Set a new password. |

## Sessions and connection

| Message | Cause | Fix |
| --- | --- | --- |
| **You were signed out after a period of inactivity.** | The idle timeout passed. | Sign in again. The tenant Security Policy sets the timeout. |
| **Your session expired.** | The session reached its maximum age, or was revoked. | Sign in again. |
| **Cannot reach the control plane** | The Control Plane did not answer. Your session is still valid. | Wait. The Console retries every 5 seconds. |
| **This page's security token is stale** (`AUTH_CSRF_001`) | The page's CSRF token no longer matches. | Reload the page. |

## Pages and actions

| Message or code | Cause | Fix |
| --- | --- | --- |
| "You do not have permission to access that page." | You lack the page's navigation permission. | Ask for a role that grants it. See [Permissions](../reference/permissions.md). |
| **The service refused this request** (`FORBIDDEN`, `AUTHZ_DENIED`) | You lack the permission the action needs. | Ask an administrator for access. |
| **The service refused this grant** (`PRIVILEGE_ESCALATION_DENIED`) | You tried to grant a permission you do not hold. | Ask someone who holds the role to make the change. |
| **Multi-factor authentication is required** (`MFA_ENROLLMENT_REQUIRED`) | The realm requires MFA and your account has no factor. | Add a factor. See [Set up multi-factor authentication](../account/set-up-mfa.md). |
| **Your organization requires a passkey** (`PASSKEY_ENROLLMENT_REQUIRED`) | The realm requires a passkey and your account has none. | Add one. See [Set up multi-factor authentication](../account/set-up-mfa.md). |
| **Your organization requires your passkey** (`PASSKEY_VERIFICATION_REQUIRED`) | Your session was not proved with a passkey. | Confirm with it when asked. |
| "Passkeys do not work at this address." | A browser ties a passkey to a host name, and the Console is open at an IP address or another name. | Open the address the message names. |
| **This action needs a fresh identity check** (`STEP_UP_REQUIRED`) | The action needs a recent MFA check. | Select **Verify identity**, then submit the action again. |
| "This is platform administration. Switch to the platform scope to use it." (`PLATFORM_SCOPE_REQUIRED`) | The action runs only at platform scope. | Switch to **Platform**. See [Switch realm or platform scope](../realms/switch-scope.md). |
| "Select a tenant to use this operation." (`REQUEST_REALM_REQUIRED`) | The action needs a realm. | Select a realm in the scope selector. |

## Related

- [Sign in to the Console](../account/sign-in.md)
- [Error messages and codes](../reference/error-codes.md)
- [Realms and scopes](../concepts/realms-and-scopes.md)
