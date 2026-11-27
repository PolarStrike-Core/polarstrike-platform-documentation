---
description: "Add an OpenID Connect provider for single sign-on, map its claims and groups to roles, and test discovery and keys."
tags: [Platform, Identity, OIDC, SSO]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Configure OIDC single sign-on

An OIDC provider lets users sign in with **Continue with {provider name}** on the sign-in page. The Control Plane can create the account on first sign-in and grant roles from the provider's groups.

## Before you begin

- `integrations:read` to open **Identity Providers**, and `integrations:oidc:manage` to add or change a provider. See [Permissions](../reference/permissions.md).
- A license that includes enterprise authentication. Creating, enabling or making a provider default is refused with `FEATURE_NOT_LICENSED` otherwise. See [Licensing states](../concepts/licensing-states.md).
- A client registered at your identity provider, with its issuer URL, client ID and client secret, and the Control Plane redirect URI registered there. Store the client secret as a Control Plane secret, or use a `vault:` or `kms:` reference. See [Store and rotate secrets](../administration/manage-secrets.md).

## Add the provider

1. Open **Management** > **Identity Providers**. The **OIDC** tab is selected.
2. Select **Add OIDC provider**.
3. Under **Provider**, enter **Provider name**, **Issuer URL** and **Client ID**. Keep **Enabled** and **Display on login** on. Turn on **Default sign-in provider** if this provider gets the primary button.
4. Under **Connection**, choose the **Client secret reference** and enter the **Redirect URI**. Leave the optional endpoints blank to use issuer discovery. **Scopes (separated by spaces)** defaults to `openid profile email`.
5. Under **Claim mappings**, check the defaults: `subject` from `sub`, `email` from `email`, `display_name` from `name`, `groups` from `groups`. The subject mapping is locked to `sub`.
6. Under **Security and provisioning**, set the options below.
7. Under **Group role mappings**, map each exact external group name to a realm role.
8. Select **Create provider**.

| Option | Default | Effect |
| --- | --- | --- |
| **Allowed email domains (blank allows any domain)** | Blank | Refuses accounts outside the listed domains |
| **Require verified email** | On | Refuses an unverified email claim |
| **Create users on first sign-in** | On | Creates the account at the first successful sign-in |
| **Enforce PKCE** | On | Uses PKCE in the authorization code flow |
| **Validate the authentication nonce** | On | Checks the nonce in the ID token |
| **Clock tolerance (seconds)** | 60 | 0 to 600 |
| **JWKS refresh interval (seconds)** | 3600 | 60 to 86400 |
| **Default role** | No default role | Role granted to every account from this provider |

## Test the provider

Select the provider row. In the detail sheet, select **Test discovery** and **Test JWKS**. The status badge shows the result, and a failure appears as an alert line with `OIDC_DISCOVERY_001` or `OIDC_JWKS_001`.

{% hint style="success" %}
Sign out and open the sign-in page. **Continue with {provider name}** appears, and signing in with it creates or links your account.
{% endhint %}

## Change, disable or remove the provider

- **Edit configuration** saves with **Save configuration**. Saving revokes the provider's active user sessions. After accounts exist, the issuer and client ID cannot change. Create a new provider for a different identity source.
- **Disable** stops sign-in through the provider. **Set default** makes an enabled provider the default.
- **Remove provider** stops single sign-on and revokes sessions. Identity records and sign-in history are retained.

## Errors

| Code | Meaning |
| --- | --- |
| `OIDC_PROVIDER_001` | A required field is missing, a URL is invalid, or the `openid` scope is absent. |
| `IDENTITY_PROVIDER_CHANGED` | The configuration changed since you opened it. Select **Reload configuration**. |
| `VALIDATION_001` "secret must use a secret:, vault:, or kms: reference" | Choose a stored secret instead of a raw value. |
| `OIDC_DISCOVERY_001`, `OIDC_JWKS_001` | The issuer's discovery document or key set could not be fetched. |
| `STEP_UP_REQUIRED` | Verify your identity, then save again. |

## Next steps

- [Configure SAML sign-in](configure-saml.md)
- [Provision users with SCIM](provision-with-scim.md)
- [Set the tenant Security Policy](../administration/set-the-security-policy.md)
