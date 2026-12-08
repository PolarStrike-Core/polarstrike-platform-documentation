---
description: "Store the encrypted secrets that integrations, identity providers and components use, rotate or revoke them, and see how they are protected."
tags: [Platform, Administration, Secrets]
publishedAt: "2026-11-20"
updatedAt: "2026-12-06"
---

# Store and rotate secrets

**Administration**, **Secrets** holds the encrypted secrets of a tenant: passwords, API keys, files and certificates that integrations, identity providers and components use. A form never holds a secret itself, only a reference to one stored here. A stored value is never shown again.

| You want to | Read |
| --- | --- |
| See the tenant's secrets | [Find a secret](#find-a-secret) |
| Store a new secret | [Add a secret](#add-a-secret) |
| Replace a value, or stop a secret from working | [Rotate or revoke a secret](#rotate-or-revoke-a-secret) |
| See how secrets are protected | [Read the cryptography](#read-the-cryptography) |

## Before you begin

- The tenant selected in the scope menu. See [Realms and scopes](../concepts/realms-and-scopes.md).

## Find a secret

<figure><picture><source srcset="../.gitbook/assets/platform-ops-secrets-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-secrets.webp" alt="The Secrets page listing the secrets of the tenant with their kind, status, expiry, last rotation and creation time, and the Cryptography button"></picture><figcaption><p>Secrets</p></figcaption></figure>

Each row shows the secret's **Name**, **Kind**, **Status**, when it **Expires**, when it was **Rotated** and **Created**.

1. **Status**: keeps the secrets that are **Active**, **Expired** or **Revoked**.
2. **Kind**: keeps one kind of secret.
3. **Add secret**: stores a new secret. See [Add a secret](#add-a-secret).

**Cryptography**, above the filters, shows how secrets are protected. See [Read the cryptography](#read-the-cryptography).

Each row also holds **Copy reference**, which copies the reference a form uses, **Rotate** and **Revoke**.

## Add a secret

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-secret-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-secret.webp" alt="The Add secret sheet with API key chosen as the kind, the name, the key, the optional identifier hint and expiry, and the Save secret button"></picture><figcaption><p>Add a secret</p></figcaption></figure>

1. **Name**: a name others recognize, for example `siem-hec-token`.
2. **Kind**: **Username and password**, **API key**, **Secret text**, **Secret file**, **SSH private key** or **Certificate**. The fields below follow the kind.
3. **API key**: the secret itself, under **Material**. Each kind names it in its own words: **Password**, **Secret value**, **File**, **Private key** or **Private key (PEM)**. It is encrypted and never shown again. An API key also takes an **Identifier hint (optional)**, such as its prefix, so people can recognize it.
4. **Expires (optional)**: the date after which the secret counts as expired. Only an API key and a certificate have it.
5. **Save secret**: stores the secret.

A secret picker in any form also offers **Create new secret…**, which opens the same sheet. The sheet keeps an unsaved draft in this page only; leaving or reloading the page clears it.

## Rotate or revoke a secret

To replace the value, select **Rotate** on the row, enter the **New material**, and select **Rotate secret**. Every reference keeps working with the new value.

To stop a secret from working, select **Revoke** on the row and confirm. Integrations that reference it lose access at once.

{% hint style="warning" %}
Revoking a secret breaks every integration and provider that uses it. Rotate it instead when you only need a new value.
{% endhint %}

## Read the cryptography

Select **Cryptography**. The sheet shows whether secrets are protected with **Post-quantum** or **Classical only** algorithms, the **Suites in use**, whether FIPS mode is on, and the **Key inventory**.

**Rotate wrapping key** and **Rotate attestation key** start using new key material for future operations. The previous key is kept, so existing secrets and certificates stay valid.

In Platform administration, **Secrets** lists the **Platform secrets** owned by the deployment, and the secrets of every tenant. For each platform secret you choose which tenants may use it in integrations, also see its details, or also rotate it.

## Who can do what

| You want to | Permission |
| --- | --- |
| See secrets | `secrets:read` |
| Add, rotate or revoke a secret | `secrets:manage` |
| Rotate the wrapping or attestation key | `crypto:rotate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Add secret** is missing | You can read secrets but not manage them. | Ask an administrator. |
| An integration stopped working after a change | The secret it uses was revoked or expired. | Store a new secret and choose it in the integration. |
| "This credential kind cannot be rotated with this form." | That kind of secret is replaced, not rotated. | Add a new secret and choose it where the old one was used. |
| "Select a realm with secret read access." | No tenant is selected, or you cannot read its secrets. | Choose the tenant in the scope menu. |

## Next steps

- [Configure email delivery](configure-smtp.md)
- [Add an integration from the Catalog](add-an-integration.md)
- [Configure OIDC single sign-on](../identity/configure-oidc.md)
