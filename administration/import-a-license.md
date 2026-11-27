---
description: "Apply your organization license to the deployment by importing the signed document, activating online with an activation code, or exchanging files offline."
tags: [Platform, Administration, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Import a license

**Management** > **Licensing** shows what the deployment is entitled to run, how much licensed capacity is in use, and the signed documents that grant it. You apply a license here in one of three ways: import the signed document, activate online, or exchange request and response files with PolarStrike Cloud offline.

## Before you begin

- Platform scope. License documents are managed at platform scope only. See [Switch realm or platform scope](../realms/switch-scope.md).
- `licenses:read` to open **Licensing**, and platform `licenses:manage` to import, activate or revoke. Without it, the buttons show "Requires platform licenses:manage permission." See [Permissions](../reference/permissions.md).
- Your license from PolarStrike Cloud: the signed document, or its activation code. See [Product activation](https://polarstrike.com/docs/platform/licensing) on the PolarStrike website.

## Import the signed document

1. Open **Management** > **Licensing** and select **Import licence**. During the trial it reads **Upgrade licence**.
2. Select **Choose file** and pick the license file, or paste the **Licence payload**, **Signing key ID** and **ECDSA P-256 signature**. The **Signature algorithm** is `ecdsa-p256-sha256`.
3. Select **Import**.

The header shows the customer name, serial and term, and the **Entitlements** tab shows each product's state.

## Activate online

1. In **PolarStrike Cloud link**, select **Activate online**.
2. Enter the **Activation code**. In PolarStrike Cloud it is under **Licenses**, on the license, as **Activation code**.
3. Select **Activate** and follow the four steps of the progress list.

An online activation renews itself. **Last reconcile** and **Next reconcile** show when, and **Reconcile now** runs it at once.

## Activate offline

{% tabs %}
{% tab title="Export the request" %}
1. In **PolarStrike Cloud link**, select **Export request**.
2. Choose **Activation**, or **Renewal (reconciliation)** for an offline installation that renews.
3. Select **Export and download**. The Console shows **Request exported**.
4. Carry the file to PolarStrike Cloud and download the response.
{% endtab %}
{% tab title="Import the response" %}
1. Select **Import response**.
2. Select **Choose response file**.
3. Read **What this response changes**.
4. Select **Apply**.
{% endtab %}
{% endtabs %}

## Check the result

<figure><picture><source srcset="../.gitbook/assets/platform-licensing-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-licensing.png" alt="The Licensing page with the license summary and the Entitlements tab listing each product with its state"></picture><figcaption><p>Licensing with the Entitlements tab.</p></figcaption></figure>

| Tab | Shows |
| --- | --- |
| **Entitlements** | Each product's **Licence**, **State**, **Installed**, **Expires** and **Attention** |
| **Capacity** | Each meter, its window, enforcement and usage |
| **Capabilities** | Each feature, whether it is licensed and in the build |
| **Documents** | Each imported document with its serial, type, verdict, issue and expiry dates |
| **Enforcement** | Whether enforcement is **Armed**, installation binding and trusted signing keys |
| **Usage reporting** | Usage reports sent to PolarStrike Cloud |

{% hint style="warning" %}
**Apply revocation list** removes the entitlements of revoked documents. Apply only a revocation list issued for your organization.
{% endhint %}

## Errors

| Code | Meaning |
| --- | --- |
| `LICENSE_INVALID_SIGNATURE`, `LICENSE_SIGNATURE_MALFORMED` | The signature does not verify, or is malformed. |
| `LICENSE_UNKNOWN_SIGNING_KEY`, `LICENSE_SIGNING_KEY_UNTRUSTED` | The signing key is not trusted on this deployment. |
| `LICENSE_ALREADY_IMPORTED` | This document is already imported. |
| `LICENSE_REALM_BINDING_MISMATCH`, `LICENSE_MACHINE_BINDING_MISMATCH` | The document is bound to another deployment. |
| `LICENSE_SEQUENCE_ROLLBACK` | The document is older than one already applied. |
| `LICENSE_REVOKED` | The document is revoked. |
| `LICENSE_ACTIVATION_INVALID` | The activation code is not valid. |
| `LICENSE_OFFLINE_REQUEST_UNKNOWN` | The response does not match a pending exported request. |
| `VALIDATION_001` "entitlement product_key '{key}' is not licensable" | The document names a product this release does not offer. |

## Next steps

- [Licensing states](../concepts/licensing-states.md)
- [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md)
- [Enroll a Node](../infrastructure/enroll-a-node.md)
