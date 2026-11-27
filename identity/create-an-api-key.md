---
description: "Create a scoped API key for a script or integration, restrict where it can be used, and rotate, delete or turn it into a honey token."
tags: [Platform, Identity, API keys]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create an API key

An API key authenticates a script, an integration or another product to the Control Plane API without a Console session. A key carries scopes: the permissions it may use. **Management** > **API Keys** lists the keys of the current realm.

## Before you begin

- `api_keys:read` to open **API Keys**, `api_keys:create` to create a key, `api_keys:rotate` to rotate one and `api_keys:revoke` to delete one. See [Permissions](../reference/permissions.md).
- The list of permissions the caller needs. See [Permissions](../reference/permissions.md).

## Create the key

1. Open **Management** > **API Keys** and select **Create API key**.
2. Enter **Name** (at least 2 characters) and an optional **Description**.
3. Choose the **Environment**: `dev`, `staging` or `production`.
4. Optional: set **Expires at**, **Allowed IPs or CIDRs** and **Allowed origins**. Blank allows any value.
5. Tick the scopes the key needs, or select a preset. For example, the preset **Polaris Atlas connector key** ticks `internal:alerts:read` and `internal:alerts:write` for the Polaris connector to Atlas.
6. Select **Create API key**.
7. Copy the secret under "Secret for {name}: shown once. Store it before closing this panel.", then select **Close secret panel**.

The caller sends the key in the `Authorization` header as a bearer credential. See [API reference](../reference/api.md).

{% hint style="danger" %}
The secret is shown once and cannot be recovered. Store it in the caller's secret store before you close the panel.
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
