---
description: "Register a SAML identity provider from its metadata, give it the Console's addresses, and enable, change or delete it."
tags: [Platform, Identity, SAML, SSO]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Configure SAML sign-in

A SAML provider lets people sign in through an identity provider that speaks SAML 2.0. You paste the metadata your identity provider publishes into the Console, then give the identity provider the two addresses the Console shows for it.

## Before you begin

- A License that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).
- The metadata file of your identity provider, an XML document with its endpoints and signing certificates.

## Who can do what

| Action | Permission |
| --- | --- |
| Open **Identity Providers** | `integrations:read` |
| Add, enable, change or delete a SAML provider | `saml:manage` |

## Find your SAML providers

<figure><picture><source srcset="../.gitbook/assets/platform-access-saml-providers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-saml-providers.webp" alt="The SAML section of Identity Providers with each provider, its status, its default role, the two addresses to give the identity provider, and the row actions"></picture><figcaption><p>SAML providers</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Identity Providers**, then **SAML**.

1. **Add SAML provider** registers a new identity provider.
2. **Default role** is the role everyone who signs in through the provider gets. **No role granted** gives none.
3. **SP URLs (configure these in the IdP)** shows the two addresses the identity provider needs: **ACS**, where it sends people back after sign-in, and **Metadata**, where it reads the Console's own settings.
4. **The row actions** open when you select a provider's row: enable or disable the provider, edit its configuration, or delete it.

## Add the provider

<figure><picture><source srcset="../.gitbook/assets/platform-access-add-saml-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-add-saml.webp" alt="The Add SAML provider sheet with provider name, service provider entity ID and the identity provider metadata XML"></picture><figcaption><p>Add a SAML provider</p></figcaption></figure>

Select **Add SAML provider**.

1. **Provider name** is how people see the provider.
2. **SP entity ID** is the name your identity provider knows the Console by. Use the same value in both places.
3. **IdP metadata XML** takes the metadata your identity provider publishes. Paste the whole document.

Choose a **Default role** if everyone who signs in should get one, then select **Add provider**. The new provider appears in the list with its two addresses: enter them in the application settings of your identity provider.

## Change or remove the provider

- **Edit configuration**, in the row actions, changes the **Default role** or replaces the metadata with **Replacement IdP metadata XML**. Leave the metadata empty to keep the current one. Select **Save configuration**. Changing the trust or the role signs out the people who signed in through the provider.
- **Enable** and **Disable** turn sign-in through the provider on and off.
- **Delete** stops sign-in through the provider at once. Confirm with **Delete**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This feature is not in your license** | The License does not include enterprise authentication. | Add it to your License. See [Licensing states](../concepts/licensing-states.md). |
| **The default role is not available in this realm. Choose an existing role id or name.** | The role you chose no longer exists in this tenant. | Choose another role. |
| **This SAML provider changed after you loaded it. Reload and review its current configuration before saving.** | Someone else saved the provider first. | Close the sheet, open it again and make your change. |
| **This SAML identity conflicts with an existing account. Ask an administrator to review its provider binding.** | A person signing in matches an account that belongs to another provider. | Review that account before letting the person in. See [Manage a user account](manage-a-user.md). |

## Next steps

- [Configure OIDC single sign-on](configure-oidc.md)
- [Provision users with SCIM](provision-with-scim.md)
- [Assign a role](assign-a-role.md)
