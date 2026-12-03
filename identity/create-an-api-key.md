---
description: "Create a scoped API key for a script or integration, restrict where it can be used, and rotate, delete or turn it into a honey token."
tags: [Platform, Identity, API keys]
publishedAt: "2026-11-20"
updatedAt: "2026-11-29"
---

# Create an API key

An API key authenticates a script, an integration or another product to the Control Plane API without a Console session. A key carries scopes: the permissions it may use. **Management** > **API Keys** lists the keys of the current realm.

## Before you begin

- `api_keys:read` to open **API Keys**, `api_keys:create` to create a key, `api_keys:rotate` to rotate one and `api_keys:revoke` to delete one. See [Permissions](../reference/permissions.md).
- The list of permissions the caller needs. See [Permissions](../reference/permissions.md).

## Create the key

1. Open **Management** > **API Keys** and select **Create API key**. The **New API key** page has sections for key details, access restrictions and permissions.
2. Enter **Name** (at least 2 characters) and an optional **Description**.
3. Choose the **Environment**: `dev`, `staging` or `production`.
4. Optional: set **Expires at** to a future time. Under **Access restrictions**, enter allowed IP addresses or CIDRs and allowed origins. Empty restriction fields allow any IP or origin; an empty expiry means no expiration.
5. Under **Permissions**, choose a **Permission preset** for a product or service and select **Include permissions**, or search and include individual rows. Presets add to the current selection. Review and remove permissions in **Included in the API key** before continuing. Only eligible API-key permissions are offered.
6. Select **Create API key** in the page header.
7. Copy the one-time secret from **API key created**, store it securely, then select **Done** to return to the list.

The caller sends the key in the `Authorization` header as a bearer credential. See [API reference](../reference/api.md).

Product permissions are limited to supported API routes and the creator's current access. Removing a permission or disabling the creator removes that access from the key too. Selecting several product presets combines their permissions; it does not grant access outside the key's tenant.

{% hint style="danger" %}
The secret is shown once and cannot be recovered. Store it in the caller's secret store before leaving the page. Changing accounts or realms clears the secret from the Console.
{% endhint %}

## Rotate a key

Select the key row, then **Rotate**. The current key is retired and a replacement secret is shown once.

## Turn a key into a honey token

A honey token stays live-looking: every use is answered with a decoy response and raises a critical security alert. Select the key, then **Honey token**. To convert several keys, select their rows and choose **Honey token** from the bulk actions.

## Delete a key

Select the key, then **Delete**. Services using it lose access immediately, and the key cannot be recovered.

## Errors

| Code | Meaning |
| --- | --- |
| `API_KEY_SCOPE_001` | No scope, or an unregistered scope, was selected. |
| `API_KEY_NAME_TAKEN` | An active key in this realm already has this name. |
| `API_KEY_CREATE_001` | **Expires at** is in the past. |
| `API_KEY_ROTATE_001` | Only an active key can be rotated. |
| `VALIDATION_001` "invalid IP or CIDR allowlist entry" | Correct the address list. |

## Next steps

- [API reference](../reference/api.md)
- [Create a service account](create-a-service-account.md)
- [Run an access review](run-an-access-review.md)
