---
description: "Store an encrypted secret for integrations, providers and components, rotate its value, and revoke it."
tags: [Platform, Administration, Secrets]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Store and rotate secrets

**Management** > **Secrets** holds the encrypted secrets that integrations, identity providers and components reference. A form never stores a raw secret: it stores a reference to a secret kept here, or a `vault:` or `kms:` reference. The API never returns a secret value.

## Before you begin

- A tenant selected in the scope selector. See [Switch realm or platform scope](../realms/switch-scope.md).
- `secrets:read` to open **Secrets**, and `secrets:manage` to add, rotate or revoke one. Without `secrets:manage`, **Add secret** is hidden. See [Permissions](../reference/permissions.md).

## Add a secret

1. Open **Management** > **Secrets** and select **Add secret**.
2. Enter a **Name**, for example `smtp-password`.
3. Choose the **Kind**: **Username and password**, **API key**, **Secret text**, **Secret file**, **SSH private key** or **Certificate**.
4. Enter the value. For an API key or a certificate, you can set **Expires (optional)**.
5. Select **Save secret**.

The value is encrypted at rest and never returned by the API. You can also create a secret from any secret picker with **Create new secret**.

## Rotate a secret

1. Select **Rotate** on the secret row.
2. In **Rotate {name}**, enter the new value.
3. Select **Rotate secret**.

References keep working with the new value.

## Revoke a secret

Select **Revoke** on the row and confirm with **Revoke**. Integrations that reference the secret lose access immediately.

{% hint style="warning" %}
Revoking a secret breaks every integration and provider that references it. Rotate the value instead when you only need to change it.
{% endhint %}

## Cryptography

Select **Cryptography** on the page's header to see how secrets are protected: **Post-quantum** or **Classical only**, the suites in use, the key inventory and the supported suites. Holders of platform `crypto:rotate` find **Rotate wrapping key** and **Rotate attestation key** under **More actions**.

Deployment credentials that tenant integrations must not resolve are kept separately as **Platform credentials** in **Management** > **Configuration** > **Trust & PKI**.

## Errors

| Code | Meaning |
| --- | --- |
| `SECRET_REF_001` | The secret reference is malformed. |
| `SECRET_REF_404` | The referenced secret does not exist. |
| `SECRET_FIELD_001`, `SECRET_FIELD_002` | A secret field is missing or invalid. |
| `SECRET_COMMAND_CONFLICT` | Another change to this secret is in progress. |

## Next steps

- [Configure email delivery](configure-smtp.md)
- [Add an integration from the Catalog](add-an-integration.md)
- [Configure OIDC single sign-on](../identity/configure-oidc.md)
