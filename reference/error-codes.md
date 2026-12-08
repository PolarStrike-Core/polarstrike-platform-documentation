---
description: "Read the Console's error panel, copy its details for a support case, and look up the code in those details to learn what was refused."
tags: [Platform, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Error messages and codes

When the Control Plane refuses or fails a request, the Console shows an error panel that says what failed, why it may have happened and what to do. The panel never shows a code. **Copy error details** puts the code on your clipboard, and this page explains each one.

## Read the error panel

<figure><picture><source srcset="../.gitbook/assets/platform-ops-error-panel-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-error-panel.webp" alt="The error panel on a page whose data was refused, with the title, the service's sentence, the possible causes, what to do, and the Retry and Copy error details buttons"></picture><figcaption><p>The error panel</p></figcaption></figure>

1. **Title**: what went wrong, in plain words, for example "You do not have permission to do this". Under it, the Control Plane's own sentence when it sent one.
2. **Possible causes**: the usual reasons for this refusal.
3. **What to do**: the steps that resolve it, most likely first.
4. **Retry**: sends the request again. It shows only where retrying can help. Where it cannot, the panel offers **Sign in again** when your session ended, or **Verify identity** when the action needs a fresh second step.
5. **Copy error details**: copies one line for a support case. It holds the title, the Control Plane's sentence and a reference made of the code, the response status and the request's reference number, separated by " | ".

A short notice after a failed action, such as a save, uses the same words as the panel: the sentence first, then the first thing to do. It never shows a code either.

## Find the code in the copied details

Paste the copied line anywhere. The reference is at the end: first the code or codes, such as `AUTHZ_DENIED`, then the response status, then the request reference. Give the whole line to whoever helps you: the request reference lets them find the exact request in the Control Plane's records.

Look the code up below. The title tells you the same as the panel; the code tells you exactly which rule refused the request. Several codes can share one title.

## Codes and titles

### Sign-in

| Code | Title on the panel |
| --- | --- |
| `AUTH_LOGIN_003` | Sign-in failed |
| `INVALID_CREDENTIALS` | Sign-in failed |
| `LDAP_LOGIN_001` | The directory refused the sign-in |
| `LDAP_BIND_001` | The directory could not be reached for sign-in |
| `AUTH_LOGIN_LOCKED` | Too many sign-in attempts |
| `AUTH_LOGIN_BUSY` | Another sign-in is in progress |
| `LOCAL_LOGIN_DISABLED` | Password sign-in is turned off |
| `TEMPORARY_ADMIN_EXPIRED` | The temporary credential expired |
| `TEMPORARY_ADMIN_INVALID` | The temporary credential was refused |

### Sessions

| Code | Title on the panel |
| --- | --- |
| `UNAUTHENTICATED` | Your session ended |
| `SESSION_IDLE_TIMEOUT` | You were signed out after a period of inactivity |
| `SESSION_REVOKED` | Your session was ended |
| `REAUTHENTICATION_REQUIRED` | Please confirm it is you |
| `STEP_UP_REQUIRED` | This action needs a fresh identity check |

### Second step and passkeys

| Code | Title on the panel |
| --- | --- |
| `MFA_REQUIRED` | A second sign-in step is needed |
| `MFA_ENROLLMENT_REQUIRED` | Multi-factor authentication is required |
| `MFA_CODE_INVALID` | The code was not accepted |
| `AUTH_MFA_001` | The code was not accepted |
| `AUTH_MFA_002` | That sign-in method is already set up |
| `AUTH_MFA_003` | No authenticator app is set up |
| `AUTH_MFA_004` | The authenticator setup expired |
| `RECOVERY_CODE_INVALID` | The recovery code was not accepted |
| `PHISHING_RESISTANT_MFA_REQUIRED` | A passkey is required |
| `AUTH_PASSKEY_REQUIRED` | A passkey is required |
| `PASSKEY_REQUIRED_BY_POLICY` | Your organization requires a passkey |
| `PASSKEY_ENROLLMENT_REQUIRED` | Add a passkey to continue |
| `PASSKEYS_NOT_CONFIGURED` | Passkeys are not set up here |
| `PASSKEY_ALREADY_REGISTERED` | This passkey is already registered |
| `PASSKEY_CEREMONY_INVALID` | The passkey check did not complete |
| `PASSKEY_LIMIT_REACHED` | You have the maximum number of passkeys |
| `PASSKEY_NAME_INVALID` | The passkey name was not accepted |
| `PASSKEY_NOT_RECOGNIZED` | This passkey was not recognized |
| `PASSKEY_NOT_REGISTERED` | No passkey is registered |
| `PASSKEY_SESSION_REQUIRED` | Sign in again with your passkey |
| `PASSKEY_SIGN_IN_DISABLED` | Passkey sign-in is turned off |
| `PASSKEY_SIGN_IN_FAILED` | Passkey sign-in failed |
| `PASSKEY_SUSPENDED` | This passkey is suspended |

### Passwords and account state

| Code | Title on the panel |
| --- | --- |
| `AUTH_PASSWORD_004` | The password does not meet the rules |
| `PASSWORD_POLICY_VIOLATION` | The password does not meet the rules |
| `AUTH_PASSWORD_REUSED` | That password was used before |
| `PASSWORD_CHANGE_REQUIRED` | A password change is required first |
| `REALM_SUSPENDED` | This account is suspended |
| `EMAIL_NOT_VERIFIED` | Your email address is not verified |
| `EMAIL_TAKEN` | That email address is already in use |

### Permissions and request safety

| Code | Title on the panel |
| --- | --- |
| `FORBIDDEN` | You do not have permission to do this |
| `DENIED` | You do not have permission to do this |
| `AUTHZ_DENIED` | You do not have permission to do this |
| `AUTH_PERMISSION_001` | You do not have permission to do this |
| `PERMISSION_001` | You do not have permission to do this |
| `API_KEY_SCOPE_001` | This key cannot do that |
| `ORG_ROLE_REQUIRED` | Your role in this organization does not allow this |
| `PRIVILEGE_ESCALATION_DENIED` | You cannot grant more access than you hold |
| `DUAL_CONTROL_REQUIRED` | A second person must approve this |
| `CRITICAL_PERMISSION_ACKNOWLEDGEMENT_REQUIRED` | Confirm the critical permission |
| `AUTH_CSRF_001` | This page's security check is out of date |
| `CSRF_INVALID` | This page's security check is out of date |
| `REQUEST_ORIGIN_INVALID` | The request came from an unexpected address |
| `METHOD_NOT_ALLOWED` | This action is not available here |
| `RATE_LIMITED` | Too many requests |

### General

| Code | Title on the panel |
| --- | --- |
| `VALIDATION` | Some of what you entered was not accepted |
| `VALIDATION_001` | Some of what you entered was not accepted |
| `VALIDATION_ERROR` | Some of what you entered was not accepted |
| `CONFLICT` | This cannot be done in the current state |
| `INTERNAL` | Something failed on our side |
| `INTERNAL_ERROR` | Something failed on our side |
| `DATABASE_UNAVAILABLE` | Stored data cannot be reached right now |
| `OUTBOX_LAGGING` | Background work is running behind |
| `FEATURE_UNAVAILABLE` | This feature is not available |
| `FEATURE_NOT_LICENSED` | This feature is not in your license |
| `SOMETHING_ELSE` | The request could not be completed |

### Members, roles and groups

| Code | Title on the panel |
| --- | --- |
| `ACCESS_CHANGED` | Your access changed |
| `ACCESS_LIMIT_REACHED` | A limit was reached |
| `ACCESS_REVIEW_NOT_ENACTABLE` | This access review cannot be applied |
| `ALREADY_MEMBER` | This person is already a member |
| `MEMBER_CHANGED` | This changed while you were working on it |
| `LAST_ADMINISTRATOR` | The last administrator cannot be removed |
| `SELF_ROLE_CHANGE` | You cannot change your own role |
| `ROLE_IN_USE` | This role is still assigned |
| `ROLE_NAME_TAKEN` | Something with that name or value already exists |
| `ROLE_NOT_BINDABLE` | This role cannot be assigned here |
| `ROLE_NOT_GRANTABLE` | You cannot assign this role |
| `ROLE_PROTECTED` | This role is built in and cannot be changed |
| `GROUP_DIRECTORY_MANAGED` | This group is managed by your directory |
| `GROUP_NAME_TAKEN` | Something with that name or value already exists |
| `INVITATION_INVALID` | This invitation cannot be used |

### Single sign-on, directories and provisioning

| Code | Title on the panel |
| --- | --- |
| `SSO_REQUIRED` | Your organization requires single sign-on |
| `SSO_NOT_CONFIGURED` | Single sign-on is not set up |
| `SSO_BREAK_GLASS_REQUIRED` | Keep a break-glass account first |
| `SSO_STATE_INVALID` | Single sign-on did not complete |
| `SAML_REQUEST_NOT_BOUND` | Single sign-on did not complete |
| `SAML_ACCOUNT_UNAVAILABLE` | Your single sign-on account cannot be used |
| `SAML_METADATA_UNREACHABLE` | The identity provider's settings could not be read |
| `SAML_IDENTITY_CONFLICT` | This identity is linked to another account |
| `SAML_PROVIDER_CHANGED` | This changed while you were working on it |
| `SAML_ROLE_NOT_FOUND` | A mapped role no longer exists |
| `OAUTH_EMAIL_UNVERIFIED` | Your email is not verified with that provider |
| `OAUTH_PROVIDER_ERROR` | The sign-in provider returned an error |
| `OAUTH_STATE_INVALID` | The sign-in did not complete |
| `LDAP_EMAIL_CHANGE_REQUIRES_REVIEW` | An email change from the directory needs review |
| `LDAP_SYNC_INCOMPLETE` | The directory sync did not finish |
| `SCIM_UNAUTHORIZED` | The provisioning token was refused |
| `SCIM_TARGET_UNREACHABLE` | The provisioning target cannot be reached |
| `SCIM_CLIENT_CONFLICT` | Something with that name or value already exists |
| `SCIM_CLIENT_UNAVAILABLE` | A service needed for this is not answering |
| `SCIM_GROUP_TOO_LARGE` | A limit was reached |
| `SCIM_MEMBERSHIP_RESPONSE_TOO_LARGE` | A limit was reached |
| `SCIM_MUTABILITY` | That field cannot be changed |
| `SCIM_NO_TARGET` | Some of what you entered was not accepted |
| `SCIM_TOKEN_NAME_REQUIRED` | Some of what you entered was not accepted |
| `SCIM_USERNAME_REQUIRED` | Some of what you entered was not accepted |

### License

| Code | Title on the panel |
| --- | --- |
| `LICENSE_SERVICE_UNAVAILABLE` | The license service is not answering |
| `LICENSE_NOT_ISSUED` | This license has not been issued yet |
| `LICENSE_NOT_ACTIVE` | This license is not active |
| `LICENSE_ALREADY_ACTIVATED` | This license is already activated |
| `LICENSE_ACTIVATION_IN_PROGRESS` | An activation is already running |
| `LICENSE_ACTIVATION_INVALID` | The license file was not accepted |
| `LICENSE_ALREADY_REVOKED` | This is already finished |
| `LICENSE_EXPIRED` | The license expired |
| `LICENSE_REVOKED` | The license was withdrawn |
| `LICENSE_MANIFEST_REQUIRED` | The license file is incomplete |
| `LICENSE_NO_TRUSTED_KEY` | The license cannot be checked |
| `LICENSE_SIGNING_KEY_UNTRUSTED` | The license was signed with a key this deployment does not trust |
| `LICENSE_UNKNOWN_SIGNING_KEY` | The license was signed with an unknown key |
| `LICENSE_ISSUANCE_IN_PROGRESS` | The license is still being issued |
| `LICENSE_CAPACITY_EXHAUSTED` | The license limit was reached |
| `LICENSE_CAPACITY_NOT_GRANTED` | The license does not cover this |
| `LICENSE_CAPACITY_AUTHORITY_UNAVAILABLE` | A service needed for this is not answering |
| `LICENSE_LOOKUP_UNAVAILABLE` | A service needed for this is not answering |
| `LICENSE_REQUEST_FAILED` | A service needed for this is not answering |
| `LICENSE_MOVE_LIMIT_REACHED` | This license cannot be moved again |
| `LICENSE_BINDING_NOT_BOUND` | This license is not on a machine |
| `LICENSE_BINDING_RELEASE_BUSY` | This cannot be done in the current state |
| `LICENSE_BINDING_RELEASE_REFUSED` | The license could not be released |
| `LICENSE_RELEASE_ALREADY_STARTED` | A move is already in progress |
| `LICENSE_RELEASE_EXPIRED` | The move window closed |
| `LICENSE_RELEASE_NOT_STARTED` | No move has been started |
| `LICENSE_RELEASE_NO_LICENSE` | That record was not found |
| `LICENSE_RELEASE_SPENT` | This is already finished |
| `LICENSE_OFFLINE_ALREADY_ACTIVATED` | This license is already activated on this machine |
| `LICENSE_OFFLINE_HOST_TAKEN` | This license is activated on another machine |
| `LICENSE_OFFLINE_REQUEST_USED` | This request file was already used |
| `LICENSE_OFFLINE_FILE_INVALID` | The request file was not accepted |
| `LICENSE_OFFLINE_FILE_SUPERSEDED` | This file is no longer valid |
| `LICENSE_OFFLINE_MACHINE_UNKNOWN` | The request comes from an unknown machine |
| `LICENSE_OFFLINE_NOT_ACTIVE` | This license is not active |
| `LICENSE_OFFLINE_REFUSED` | The license service refused the request file |
| `LICENSE_GRANT_RECONCILIATION_NOT_REQUIRED` | Nothing needs to be reconciled |

### Legal hold, retention and audit

| Code | Title on the panel |
| --- | --- |
| `LEGAL_HOLD_ACTIVE` | A legal hold protects this data |
| `LEGAL_HOLD_ALREADY_ACTIVE` | A legal hold is already in place |
| `LEGAL_HOLD_RELEASED` | This is already finished |
| `LEGAL_HOLD_SUBJECT_NOT_FOUND` | That record was not found |
| `LEGAL_HOLD_CHECK_UNAVAILABLE` | Legal holds could not be checked |
| `EVIDENCE_RETENTION_LOCKED` | This evidence is locked for retention |
| `AUDIT_CHAIN_BROKEN` | The audit record failed its integrity check |
| `AUDIT_EXPORT_REALM_UNSUPPORTED` | This audit export is not available here |

### Notifications and email

| Code | Title on the panel |
| --- | --- |
| `NOTIFICATION_CHANNEL_FORBIDDEN` | You cannot send through this channel |
| `NOTIFICATION_AUDIENCE_REQUIRES_EXPANSION` | The audience must be checked before sending |
| `NOTIFICATION_KIND_UNKNOWN` | Some of what you entered was not accepted |
| `NOTIFICATION_IDEMPOTENCY_CONFLICT` | This action was already submitted |
| `NOTIFICATION_NOT_RECORDED` | The notification was not saved |
| `NOTIFICATION_ASSET_UNSUPPORTED` | This file type is not supported |
| `SMTP_UNAVAILABLE` | Email could not be sent |
| `SMTP_CONFIG_002` | The mail settings are incomplete |
| `SMTP_TEST_002` | The test email could not be sent |
| `SMTP_VERIFY_003` | The mail server could not be verified |
| `EMAIL_SENDER_INVALID_SECRET_REF` | The email sender's secret cannot be read |
| `EMAIL_SENDER_TEST_FAILED` | The test email failed |
| `EMAIL_SENDER_NOT_VERIFIED` | The email sender is not verified |
| `DELIVERY_UNAVAILABLE` | A service needed for this is not answering |

### Secrets, keys and certificates

| Code | Title on the panel |
| --- | --- |
| `SECRET_REF_001` | The chosen secret cannot be used |
| `SECRET_REF_404` | That record was not found |
| `SECRET_FIELD_001` | Some of what you entered was not accepted |
| `SECRET_FIELD_002` | Some of what you entered was not accepted |
| `CRYPTO_KEY_001` | The key is not valid |
| `CRYPTO_PURPOSE_001` | The key is for a different purpose |
| `CRYPTO_SUITE_001` | The algorithm is not allowed |
| `SIGNING_KEY_SEPARATION_VIOLATION` | Keys must be handled by different people |
| `SIGNING_KEY_STAGER_UNKNOWN` | Who staged this key is unknown |
| `PKI_CERTIFICATE_001` | The certificate was not accepted |
| `PKI_CSR_001` | The certificate request was not accepted |
| `PKI_DISABLED` | Certificates are not available |
| `TRUST_SERVICE_UNAVAILABLE` | A service needed for this is not answering |
| `TRUST_UNAVAILABLE` | A service needed for this is not answering |

### Indexers, Nodes and enrollment

| Code | Title on the panel |
| --- | --- |
| `INDEXER_UNAVAILABLE` | Search is temporarily unavailable |
| `INDEXER_QUERY_001` | The search was not accepted |
| `INDEXER_ENROLLMENT_ATTEMPT_INVALID` | The Indexer join attempt was refused |
| `INDEXER_ENROLLMENT_ATTEMPT_MISMATCH` | The Indexer join attempt does not match |
| `INDEXER_ENROLLMENT_AUTHORIZATION_INVALID` | The Indexer join token was refused |
| `NODE_ENROLLMENT_ATTEMPT_MISMATCH` | The Node join attempt does not match |
| `NODE_ENROLLMENT_UNCERTAIN` | It is not certain the Node joined |
| `NODE_POLICY_UNPUBLISHED_EDITS` | The Node policy has unpublished edits |
| `TELEMETRY_ROUTING_NOT_CONFIGURED` | Telemetry has nowhere to go |
| `PRODUCT_HARD_LOCKED` | This product is locked |
| `PRODUCT_SOFT_LOCKED` | This product is in its grace period |

A code that is not listed here belongs to a product. The product's documentation lists its own codes, and the panel's title and steps still apply.

## Next steps

- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
- [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md)
