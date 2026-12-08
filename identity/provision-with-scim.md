---
description: "Let your identity provider create, change and disable accounts and groups through SCIM 2.0, replace its token, pause it, and bind provisioned people to single sign-on."
tags: [Platform, Identity, SCIM]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Provision users with SCIM

With SCIM provisioning, your identity provider creates, changes and disables accounts and groups in the tenant as people join, move and leave. Each identity provider connects as a provisioning client, with a token you create in the Console. Signing in stays with OIDC, SAML or LDAP: SCIM only manages the accounts.

| You want to | Read |
| --- | --- |
| See your provisioning clients | [Find your provisioning clients](#find-your-provisioning-clients) |
| Connect an identity provider | [Create a client](#create-a-client) |
| Change a client's token | [Replace a token](#replace-a-token) |
| Let provisioned people sign in | [Bind a provisioned user to single sign-on](#bind-a-provisioned-user-to-single-sign-on) |

## Before you begin

- A License that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).
- An identity provider that supports SCIM 2.0, and an OIDC or SAML provider for provisioned people to sign in with. See [Configure OIDC single sign-on](configure-oidc.md) and [Configure SAML sign-in](configure-saml.md).

## Who can do what

| Action | Permission |
| --- | --- |
| See provisioning clients | `scim:read` |
| Create, rename, pause or resume a client, and create or delete its tokens | `scim:manage` |

## Find your provisioning clients

<figure><picture><source srcset="../.gitbook/assets/platform-access-scim-clients-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-scim-clients.webp" alt="The SCIM section of Identity Providers with search, Create client, and each provisioning client with its status and when it was created and last changed"></picture><figcaption><p>Provisioning clients</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Identity Providers**, then **SCIM**.

1. **Search clients** finds a client by name.
2. **Create client** connects a new identity provider.
3. **Status** is **Provisioning** while the client may change accounts, or **Paused**.
4. **Updated** is when the client last changed.

Select a client to open its address and its tokens.

## Create a client

<figure><picture><source srcset="../.gitbook/assets/platform-access-create-scim-client-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-create-scim-client.webp" alt="The Create client sheet for SCIM provisioning with the client name and the lifetime of its first credential"></picture><figcaption><p>Create a provisioning client</p></figcaption></figure>

Select **Create client**.

1. **Client name** names the identity provider that will provision accounts. The client owns the accounts it creates.
2. **Lifetime (days)** is how long the first token works: 90 days by default, up to 3650. 0 never expires: use it only when the token must not expire.
3. **Create client** creates the client and its first token.

The sheet then shows **Connect your identity provider**, with the **SCIM 2.0 base URL** and the **Bearer token**. Copy both into the provisioning settings of your identity provider, then select **Done**.

{% hint style="danger" %}
The token is shown once. Store it in your identity provider at once. Anyone holding it can create and change accounts in the tenant.
{% endhint %}

## Replace a token

Open the client. Its sheet shows the **SCIM 2.0 base URL** and its tokens with their **Status**, **Expires** and **Last used**.

1. Select **Create token**, enter a **Token name** and a **Lifetime (days)**, and create it.
2. Copy the token under **Bearer token: shown once. Store it before closing this panel.**, then select **Close secret panel**.
3. Enter the new token in your identity provider.
4. Delete the previous token from the list.

An identity provider that still uses a deleted token loses access at once. Replacing a token keeps the accounts the client provisioned.

Select a client to open its sheet. **More actions** in the sheet holds **Rename**, and **Pause provisioning** or **Resume provisioning**. Pausing stops every token of the client from provisioning after you confirm. Accounts and sign-in bindings are kept. Resuming accepts its unexpired tokens again.

## Bind a provisioned user to single sign-on

A provisioned person can sign in only after you bind their account to a sign-in provider. Open the person from **Users**. Under **Authentication bindings**, select **Bind identity provider**, choose the provider and enter the exact subject the provider sends for that person. See [Manage a user account](manage-a-user.md).

**Revoke**, on a binding, ends the person's sessions and removes the roles and groups that provider gave them. SCIM still owns the account.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Resume this client before issuing a credential.** | The client is paused. | Open the client and select **Resume provisioning** under **More actions**, then create the token. |
| **Store and close the current token before creating another.** | A new token is still shown. | Copy it, then select **Close secret panel**. |
| **Enter a lifetime from 0 to 3650 days.** | The lifetime is out of range or not a whole number. | Enter a whole number of days. |
| Your identity provider reports that the Console refused its token | The token expired, was deleted, or the client is paused. | Create a new token, or resume the client. |

## Next steps

- [Configure OIDC single sign-on](configure-oidc.md)
- [Configure SAML sign-in](configure-saml.md)
- [Create a group](create-a-group.md)
