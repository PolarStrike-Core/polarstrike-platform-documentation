---
description: "Register a SAML 2.0 identity provider with its metadata and configure it with the Control Plane's ACS and metadata URLs."
tags: [Platform, Identity, SAML, SSO]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Configure SAML sign-in

A SAML provider federates sign-in to an external identity provider. You register the provider's metadata in the Console, then configure the identity provider with the service provider URLs the Console shows.

## Before you begin

- `integrations:read` to open **Identity Providers**, and `saml:manage` to add or change a SAML provider. See [Permissions](../reference/permissions.md).
- A license that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).

## Register the provider

1. Open **Management** > **Identity Providers** and select the **SAML** tab.
2. Select **Add SAML provider**.
3. Enter **Name** and **SP entity ID**.
4. Optional: in **Default role (optional)**, enter a role ID or name. Blank grants no role.
5. Paste the **IdP metadata XML** exported from your identity provider, up to 1 MiB.
6. Select **Add provider**.

The Console shows **SAML provider created**.

## Configure the identity provider

The SAML table shows, for each provider, the URLs to enter at the identity provider under **SP URLs (configure these in the IdP)**:

| URL | Path on the Control Plane origin |
| --- | --- |
| ACS | `/saml/{provider id}/acs` |
| Metadata | `/saml/{provider id}/metadata` |

Copy them from the provider's detail sheet into the identity provider's application settings.

## Change or remove the provider

- **Edit configuration** lets you change **Default role (optional)** or paste **Replacement IdP metadata XML**. Leave the metadata blank to keep the current signing metadata. Trust and role changes end affected sessions and revoke the provider's grants until the next successful sign-in.
- **Disable** and **Enable** turn sign-in through the provider off and on.
- **Delete** stops sign-in through the provider immediately.

## Errors

| Code | Meaning |
| --- | --- |
| `SAML_FIELDS_REQUIRED` | Name, SP entity ID or metadata is missing. |
| `SAML_METADATA_INVALID` | The metadata has no `EntityDescriptor`, exceeds 1 MiB, contains a DOCTYPE or ENTITY, or does not parse. |
| `SAML_ROLE_NOT_FOUND` | The default role does not exist in this realm. |
| `SAML_NAME_TAKEN` | Another SAML provider has this name. |
| `SAML_PROVIDER_CHANGED` | The provider changed since you opened it. Reload and edit again. |
| `SAML_IDENTITY_CONFLICT` | At sign-in, the SAML subject collides with an account outside this provider. |
| `SAML_ASSERTION_INVALID`, `SAML_ASSERTION_REPLAYED`, `SAML_NO_NAMEID` | At sign-in, the assertion was rejected. |

## Next steps

- [Configure OIDC single sign-on](configure-oidc.md)
- [Provision users with SCIM](provision-with-scim.md)
- [Assign a role](assign-a-role.md)
