---
description: "Read the Console error panel and look up the platform error codes the Control Plane returns, with what each one means."
tags: [Platform, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Error messages and codes

When the Control Plane refuses a request, the Console shows the error panel: a title, the Control Plane's message, a next step, and a line of identifiers such as `REALM_SLUG_TAKEN | HTTP 409`. The code is stable. Quote it when you ask for help.

## Error panel titles

| Title | When | Buttons |
| --- | --- | --- |
| **Your session ended** | HTTP 401 | **Sign in again** |
| **This action needs a fresh identity check** | `STEP_UP_REQUIRED` | **Verify identity** |
| **Multi-factor authentication is required** | `MFA_ENROLLMENT_REQUIRED` | |
| **A password change is required first** | `PASSWORD_CHANGE_REQUIRED` | |
| **This account is suspended** | `REALM_SUSPENDED` | |
| **The service refused this grant** | `PRIVILEGE_ESCALATION_DENIED` | |
| **This page's security token is stale** | `AUTH_CSRF_001` | |
| **The service refused this request** | HTTP 403 | |
| **Too many sign-in attempts** | `AUTH_LOGIN_LOCKED` | |
| **Too many requests** | `RATE_LIMITED` | |
| **That record was not found** | HTTP 404 | |
| **The service rejected this request** | Other HTTP 4xx | |
| **The service failed** | HTTP 5xx | |
| **The service could not be reached** | No response | |

**Retry** appears when the page can retry the request.

## Generic codes

| Code | HTTP | Meaning |
| --- | --- | --- |
| `UNAUTHENTICATED` | 401 | The request carried no usable credential. |
| `FORBIDDEN`, `AUTHZ_DENIED` | 403 | You are not permitted. Retrying as the same identity cannot succeed. |
| `PLATFORM_SCOPE_REQUIRED` | 403 | The operation runs only at platform scope. |
| `REQUEST_REALM_REQUIRED` | | The operation needs a selected realm. |
| `NOT_FOUND` | 404 | The record does not exist, or you may not learn that it does. |
| `VALIDATION_001` | 400 | The input failed validation. The message names the field. |
| `CONFLICT` | 409 | The request contradicts current state. The message says how. |
| `ALREADY_EXISTS` | 409 | A unique value is already taken. |
| `RATE_LIMITED` | 429 | Too many requests. Wait for the `Retry-After` interval. |
| `INTERNAL_ERROR`, `SERVER_001` | 500 | A server fault. The cause is in the Control Plane logs. |
| `DATABASE_001` | 500 | A database call failed. |

## Sign-in and account codes

| Code | HTTP | Meaning |
| --- | --- | --- |
| `AUTH_LOGIN_003` | 401 | The username or password is wrong. |
| `AUTH_LOGIN_LOCKED` | 429 | Too many failed attempts locked the account or the address. |
| `AUTH_LOGIN_BUSY` | 429 | Another sign-in for this account is being checked. |
| `LOCAL_LOGIN_DISABLED` | 403 | The Security Policy turns off password sign-in. |
| `AUTH_MFA_002` | 401 | The code is wrong, reused or expired. |
| `AUTH_MFA_003` | 409 | MFA is required, so the factor cannot be removed. |
| `AUTH_MFA_METHOD_DISABLED` | 403 | The Security Policy turns off this MFA method. |
| `MFA_ENROLLMENT_REQUIRED` | 403 | The realm requires MFA and your account has no factor. |
| `STEP_UP_REQUIRED` | 403 | The action needs a fresh MFA check. |
| `PASSKEYS_NOT_CONFIGURED` | 503 | The Console is not served at an address passkeys work at. |
| `PASSKEY_CEREMONY_INVALID` | 400 | The passkey prompt expired or was already used. |
| `PASSKEY_SIGN_IN_FAILED` | 401 | The passkey sign-in was refused. |
| `PASSKEY_SIGN_IN_DISABLED` | 403 | The Security Policy allows passkeys only as the second step. |
| `PASSKEY_SUSPENDED` | 403 | The passkey may have been copied and is no longer accepted. |
| `PASSKEY_REQUIRED_BY_POLICY` | 409 | A passkey is required, so the last one cannot be removed. |
| `PASSKEY_ENROLLMENT_REQUIRED` | 403 | A passkey is required and your account has none. |
| `PASSKEY_VERIFICATION_REQUIRED` | 403 | A passkey is required and this session was not proved with one. |
| `PASSKEY_SESSION_REQUIRED` | 409 | Use a passkey in this session before requiring one of everyone. |
| `AUTH_PASSKEY_REQUIRED` | 403 | A code does not complete this where a passkey is required. |
| `AUTH_PASSWORD_004` | 401 | The current password is wrong, the new one is too weak, or the reset link was refused. |
| `AUTH_PASSWORD_REUSED` | 409 | The password is current, in your history or in a breach list. |
| `PASSWORD_CHANGE_REQUIRED` | 403 | You must change your password first. |
| `SESSION_EXPIRED`, `SESSION_IDLE_TIMEOUT` | 401 | The session ended or reached the idle timeout. |
| `REALM_SUSPENDED` | 403 | The realm is suspended or archived. |

## Licensing codes

| Code | HTTP | Meaning |
| --- | --- | --- |
| `FEATURE_NOT_LICENSED` | 403 | No active license grants the product or feature. |
| `LICENSE_READ_ONLY` | 423 | A product is read-only because usage exceeded the license. |
| `PRODUCT_SOFT_LOCKED`, `PRODUCT_HARD_LOCKED` | | The product is read-only or locked. |
| `LICENSE_CAPACITY_EXHAUSTED` | 409 | A licensed capacity, such as the Forecast feed limit, is used up. |
| `LICENSE_STATE_UNAVAILABLE` | 503 | Licensing authority cannot be confirmed right now. |

## Codes on other pages

Each task page lists the codes its actions return. See the troubleshooting pages for sign-in, enrollment and licensing, and the product spaces for product codes.

## Related

- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
- [API reference](api.md)
