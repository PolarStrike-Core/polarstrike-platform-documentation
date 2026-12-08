---
description: "Find the cause of a failed sign-in, an ended session, a missing page or a refused action, from the message the Console shows."
tags: [Platform, Troubleshooting, Sign-in]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Troubleshoot sign-in and access

Find the message the Console shows, then follow the fix. A refused action shows its cause and the next step in an error panel; see [Error messages and codes](../reference/error-codes.md) for how to read it.

| You want to | Read |
| --- | --- |
| Get past the sign-in page | [Sign-in](#sign-in) |
| Understand why you were signed out | [Sessions and connection](#sessions-and-connection) |
| Open a page or run an action you were refused | [Pages and actions](#pages-and-actions) |
| Use the right tenant or the platform scope | [Scope](#scope) |

## Sign-in

| You see | Why | What to do |
| --- | --- | --- |
| "The username or password is incorrect." | The username or the password is wrong. The same message covers an unknown user. | Check both, or reset the password. See [Reset a forgotten password](../account/reset-a-forgotten-password.md). |
| "Too many failed sign-in attempts." | Failed attempts reached the lockout threshold of the Security Policy. | Wait a few minutes, or ask an administrator to clear the lockout in the **Security** section of your user page. See [Manage a user account](../identity/manage-a-user.md). |
| "Another sign-in attempt is being checked for this account." | Two sign-ins for one account ran at once, perhaps in two tabs. | Wait a moment and try again. |
| **Password sign in** is missing, or "Password sign-in is turned off for your organization." | The Security Policy turns off password sign-in. | Use single sign-on or directory sign-in. |
| **Forgot your password?** is missing | No mail account sends account email yet. | Ask an administrator to add and verify one. See [Configure email delivery](../administration/configure-smtp.md). |
| "That code is not valid, or has already been used." | The code is wrong, was already used, or expired. | Enter the current code from your authenticator, or use a recovery code. |
| **No second factor available** | Every second step of the account is turned off by the Security Policy or unavailable. | Ask an administrator to select **Reset all MFA** on your user page. |
| "This account is suspended." | Your tenant is suspended or archived. | Ask a platform administrator to reactivate the tenant. |
| **Change temporary password** opens after sign-in | The password is temporary, expired, or must be changed. | Set a new password. |

## Sessions and connection

| You see | Why | What to do |
| --- | --- | --- |
| "You were signed out after a period of inactivity." | The idle timeout passed. | Sign in again. The Security Policy of the tenant sets the timeout. See [Set the Security Policy](../administration/set-the-security-policy.md). |
| **Your session expired** | The session reached its maximum age, or it was ended from another device or by an administrator. | Sign in again. |
| **Cannot reach the control plane** | The Control Plane did not answer. Your session is still valid. | Wait. The Console tries again every few seconds. |
| **This page's security check is out of date** | The page was open for a long time, or you signed in again in another tab. | Reload the page and try again. |

## Pages and actions

| You see | Why | What to do |
| --- | --- | --- |
| "You do not have permission to access that page." | Your role does not include the permission the page needs. | Ask for a role that grants it. See [Permissions](../reference/permissions.md). |
| **You do not have permission to do this** | Your role does not include this action, or your access changed after the page loaded. | Refresh the page, or ask an administrator for access. |
| **You cannot grant more access than you hold** | You tried to give a role or permission higher than your own. | Ask someone who holds that role to make the change. |
| **Multi-factor authentication is required** | Your tenant requires a second sign-in step and your account has none. | Add a passkey or an authenticator app. See [Set up multi-factor authentication](../account/set-up-mfa.md). |
| **Add a passkey to continue** | Your tenant requires a passkey and your account has none. | Add one. See [Set up multi-factor authentication](../account/set-up-mfa.md). |
| "Your organization requires your passkey to finish signing in." | Your session was not confirmed with a passkey. | Confirm with your passkey when asked. A code does not complete it. |
| "Passkeys do not work at this address." | A browser ties a passkey to a host name, and the Console is open at an IP address or another name. | Open the Console at the address the message names. |
| **This action needs a fresh identity check** | A sensitive action needs a recent passkey or code check. | Select **Verify identity**, then submit the action again. |
| **Too many requests** | Many requests came from your account or network in a short time. | Wait a moment and try again. |

## Scope

| You see | Why | What to do |
| --- | --- | --- |
| "This is platform administration. Switch to the platform scope to use it." | The action runs only at platform scope. | Choose **Platform administration** in the scope menu. See [Switch realm or platform scope](../realms/switch-scope.md). |
| "Select a tenant to use this operation." | The action runs inside one tenant. | Choose the tenant in the scope menu. |

## Next steps

- [Sign in to the Console](../account/sign-in.md)
- [Error messages and codes](../reference/error-codes.md)
- [Realms and scopes](../concepts/realms-and-scopes.md)
