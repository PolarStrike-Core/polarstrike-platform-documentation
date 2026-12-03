---
description: "Download your license from PolarStrike Cloud and import it directly. First import binds the license to the installation automatically."
tags: [Platform, Administration, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-11-29"
---

# Import a license

**Management** > **Licensing** shows what the deployment is entitled to run, how much licensed capacity is in use, and the signed documents that grant it. Download the license file from PolarStrike Cloud, then import it here. No activation code is needed.

## Before you begin

- Platform scope. License documents are managed at platform scope only. See [Switch realm or platform scope](../realms/switch-scope.md).
- `licenses:read` to open **Licensing**, and platform `licenses:manage` to import, activate or revoke. Without it, the buttons show "Requires platform licenses:manage permission." See [Permissions](../reference/permissions.md).
- Your signed license file from PolarStrike Cloud. Downloading it requires your configured MFA method or a passkey.
- For the first import, the installation must reach the configured License Service. Its device identity and deployment client key must already be provisioned by the Control Plane's initialization.

## Import the signed document

1. Open **Management** > **Licensing** and select **Import license**. During the trial it reads **Upgrade license**.
2. Select **Choose file** and pick the license file, or paste the **License payload**, **Signing key ID** and **ECDSA P-256 signature**. The **Signature algorithm** is `ecdsa-p256-sha256`.
3. Select **Import**.

For a newly downloaded license, the Control Plane verifies the issuer signature, proves its local device identity and obtains the machine-bound license automatically. It also enrolls the certificate used for renewal and revocation checks. The signed file itself cannot enable access on an unbound machine.

The header shows the customer name, serial and term, and the **Catalog** tab shows each product's state. A license file already bound to this installation can still be imported without network access.

## Existing activation-code licenses

Older deployments can continue their existing activation-code workflow. New downloads use **Import license** above.

1. In the license band, select **Activate online**.
2. Enter the **Activation code**. In PolarStrike Cloud it is under **Licenses**, on the license, as **Activation code**.
3. Select **Activate** and follow the four steps of the progress list.

An online activation renews itself. **Last reconcile** and **Next reconcile** show when, and **Reconcile now** runs it at once.

## Activate offline

{% tabs %}
{% tab title="Export the request" %}
1. In the license band, select **Export request**.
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

<figure><picture><source srcset="../.gitbook/assets/platform-licensing-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-licensing.png" alt="The Licensing page with the license summary and the Catalog tab listing each product with its state"></picture><figcaption><p>Licensing with the Catalog tab.</p></figcaption></figure>

| Tab | Shows |
| --- | --- |
| **Catalog** | Each product's **State**, **Edition**, **Expires**, **Capabilities** and **Meters**. Select one for its capabilities, whether each is granted, and its meters with their use and limit |
| **Capacity** | Each meter against its limit, its days, and what passing the limit does |
| **Documents** | Each imported document with its serial, type, verdict, issue and expiry dates, and the trusted signing keys |
| **Enforcement** | The days each limit was passed, and what is held back now or about to be |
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
| `LICENSE_GRANT_INVALID` | The downloaded grant is expired, not yet valid, malformed or uses an unsupported policy. Download the current license file from Cloud. |
| `LICENSE_GRANT_BINDING_MISMATCH` | The response does not match the downloaded license or this installation. Nothing from that response is admitted. |
| `LICENSE_CLOUD_UNREACHABLE` | The first import could not reach the configured License Service or verify its TLS identity. Check connectivity and try again. |
| `LICENSE_SEQUENCE_ROLLBACK` | The document is older than one already applied. |
| `LICENSE_REVOKED` | The document is revoked. |
| `LICENSE_ACTIVATION_INVALID` | The activation code is not valid. |
| `LICENSE_OFFLINE_REQUEST_UNKNOWN` | The response does not match a pending exported request. |
| `VALIDATION_001` "entitlement product_key '{key}' is not licensable" | The document names a product this release does not offer. |

## Next steps

- [Licensing states](../concepts/licensing-states.md)
- [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md)
- [Enroll a Node](../infrastructure/enroll-a-node.md)
