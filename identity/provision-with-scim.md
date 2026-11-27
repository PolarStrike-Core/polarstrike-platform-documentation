---
description: "Create a SCIM 2.0 provisioning client and bearer token so your identity provider creates and updates users in the realm."
tags: [Platform, Identity, SCIM, Provisioning]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Provision users with SCIM

SCIM provisioning lets your identity provider create and update users and groups in the realm through SCIM 2.0. Each provisioning client owns the accounts it provisions. A client authenticates with bearer tokens that you create in the Console.

## Before you begin

- `scim:read` to view clients, and `scim:manage` to create clients and tokens. See [Permissions](../reference/permissions.md).
- A license that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).
- An identity provider that supports SCIM 2.0 provisioning, and an OIDC or SAML provider for provisioned users to sign in with. See [Configure OIDC single sign-on](configure-oidc.md) and [Configure SAML sign-in](configure-saml.md).

## Create a client and a token

1. Open **Management** > **SCIM Provisioning**.
2. Enter **New client name** and select **Create client**.
3. Select the client, then **Manage credentials**.
4. Copy the **SCIM 2.0 base URL**. It is the Control Plane origin followed by `/scim/v2`.
5. Enter **Token name** and **Lifetime (days)**. The default is 90, the range 0 to 3650. Use 0 only when the token must not expire.
6. Select **Create token**.
7. Copy the token under "Bearer token: shown once. Store it before closing this panel.", then select **Close secret panel**.

Enter the base URL and the bearer token in your identity provider's provisioning settings.

{% hint style="danger" %}
The token is shown once. Store it in your identity provider immediately. Anyone holding it can provision accounts in the realm.
{% endhint %}

## Replace a token

Create a new token for the same client, configure it in the identity provider, then select **Delete** on the previous token. The identity provider using a deleted token loses access immediately.

## Pause a client

Select **Pause** to stop every credential of the client from provisioning. Existing accounts and single sign-on bindings are preserved. **Resume** accepts unexpired credentials again.

## Bind a provisioned user to single sign-on

A SCIM user signs in through an identity provider only after you bind them. On the user's detail page, under **Authentication bindings**, select **Bind identity provider**, choose the **Identity provider** and enter the exact subject, then select **Bind identity**. See [Manage a user account](manage-a-user.md).

## Errors

| Code | Meaning |
| --- | --- |
| `SCIM_CLIENT_CONFLICT` | A client has this name, or the client changed meanwhile. |
| `SCIM_TOKEN_NAME_REQUIRED`, `SCIM_TOKEN_NAME_TAKEN` | The token name is missing or already used. |
| `SCIM_CLIENT_UNAVAILABLE` | The client is paused. Resume it before issuing a credential. |
| `SCIM_TOKEN_NOT_FOUND` | The token was already deleted. |
| `SCIM_UNAUTHORIZED` | The identity provider sent a missing, expired or deleted token. |

## Next steps

- [Configure OIDC single sign-on](configure-oidc.md)
- [Configure SAML sign-in](configure-saml.md)
- [Create a group](create-a-group.md)
