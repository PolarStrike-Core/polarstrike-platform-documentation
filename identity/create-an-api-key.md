---
description: "Create a scoped API key for a script or integration, restrict where it can be used, and rotate, delete or turn it into a honey token."
tags: [Platform, Identity, API keys]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create an API key

An API key lets a script, an integration or another product call the Control Plane without a Console session. Each key may do only what its permissions allow, and only from the addresses you allow. **API Keys**, under **Identity & Access** in the navigation menu, lists the keys of the current tenant.

| You want to | Read |
| --- | --- |
| See your keys | [Find your API keys](#find-your-api-keys) |
| Create a key | [Create the key](#create-the-key) |
| Choose what a key may do | [Choose its permissions](#choose-its-permissions) |
| Check, rotate or delete a key | [Check or rotate a key](#check-or-rotate-a-key) |
| Catch a leaked key | [Turn a key into a honey token](#turn-a-key-into-a-honey-token) |

## Before you begin

- The permissions the script or integration needs. A key can only get permissions offered to API keys.
- For a long-lived integration that acts as its own identity, consider a service account instead. See [Create a service account](create-a-service-account.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open **API Keys** | `api_keys:read` |
| Create a key | `api_keys:create` |
| Rotate a key | `api_keys:rotate` |
| Delete a key or turn it into a honey token | `api_keys:revoke` |

## Find your API keys

<figure><picture><source srcset="../.gitbook/assets/platform-access-api-keys-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-api-keys.webp" alt="The API keys list with search, the Environment and Status filters, Create API key, and each key with its environment, status, scopes and last use"></picture><figcaption><p>API keys</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **API Keys**.

1. **Search keys** finds a key by its name, its environment, its status or a permission it holds.
2. **Environment** shows only the keys for **Dev**, **Staging** or **Production**.
3. **Status** shows only **Active**, **Revoked** or **Honeytoken** keys.
4. **Create API key** opens a new key.

Each row shows the key's **Scopes**, the permissions it may use, and when it was **Last used**. A live key that was never used is worth a question: it may no longer be needed.

## Create the key

<figure><picture><source srcset="../.gitbook/assets/platform-access-new-api-key-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-new-api-key.webp" alt="The New API key page with the key's name, description, environment and expiry, the allowed addresses and origins, and Create API key"></picture><figcaption><p>A new API key</p></figcaption></figure>

Select **Create API key**. The **New API key** page opens.

1. **Name** says what uses the key, at least 2 characters. Add a **Description** next to it.
2. **Environment** is **dev**, **staging** or **production**. It cannot change once the key exists.
3. **Expires at** is when the key stops working. Leave it empty for a key that never expires.
4. **Allowed IPs or CIDRs** limits the addresses the key can be used from, separated by commas. Leave it empty to allow any address.
5. **Allowed origins** limits the web origins the key can be used from. Leave it empty to allow any origin.
6. **Create API key** creates the key once it has a name and at least one permission.

{% hint style="danger" %}
The page then shows **API key created** with the secret, once. Copy it into the secret store of the script or integration, then select **Done**. The secret cannot be shown again.
{% endhint %}

## Choose its permissions

<figure><picture><source srcset="../.gitbook/assets/platform-access-new-api-key-permissions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-new-api-key-permissions.webp" alt="The Permissions part of a new API key with the permission preset, the permissions not in the key and the two permissions included"></picture><figcaption><p>Choose what the key may do</p></figcaption></figure>

Lower on the page, under **Permissions**:

1. **Permission preset** offers the permissions a product or service needs, as one bundle.
2. **Include permissions** adds the preset's permissions to the key. A preset adds to what you already included.
3. **Permissions not in the API key** lists every permission you can add. Find one with **Search permissions**, select its row and choose **Include** with the permission's name.
4. **Included in the API key** lists what the key will be able to do. Select a row and choose **Remove** to take a permission out.

Include only what the key needs. A key never does more than its creator can do now: if they lose a permission or their account is disabled, the key loses that access too.

## Check or rotate a key

<figure><picture><source srcset="../.gitbook/assets/platform-access-api-key-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-api-key-sheet.webp" alt="An API key sheet with its details, access restrictions and scopes, and Rotate and More actions in the footer"></picture><figcaption><p>An API key</p></figcaption></figure>

Select a key in the list.

1. **Details** shows the key's **Status**, how it **Starts with**, its **Environment**, when it **Expires** and when and from where it was **Last used**.
2. **Access restrictions** shows the **Allowed IPs** and **Allowed origins**. **Any** means no restriction.
3. **Rotate** replaces the key: the current one stops working and a new secret is shown once. Confirm with **Rotate**.
4. **More actions** offers **Promote to honey token** and **Delete**.

**Delete** stops the key at once, for every service that uses it. It cannot be undone. To delete several keys, tick them in the list and select **Delete selected**.

## Turn a key into a honey token

A honey token is a key you no longer use but leave in place as a trap. It still looks valid, but every use gets a decoy answer and raises a critical security alert. Use it for a key you think has leaked.

Open the key, select **More actions**, then **Promote to honey token**, and confirm. To convert several active keys, tick them in the list and select **Honey token**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Select at least one permission.** | The key has no permission yet. | Include at least one permission. |
| **Choose an expiration in the future.** | **Expires at** is in the past. | Pick a later date, or leave it empty. |
| **Permissions could not be loaded. Retry before creating a key.** | The list of permissions did not load. | Refresh the page. |
| **Available permissions changed. Review your selection.** | A permission you included is no longer offered to API keys. | Remove it from **Included in the API key**. |
| **Create API key** is greyed out | You lack the permission to create keys, or the key has no name or no permission. Point at the button to read why. | Complete the page, or ask an administrator. |

## Next steps

- [Create a service account](create-a-service-account.md)
- [See who has access](access-overview.md)
- [Run an access review](run-an-access-review.md)
