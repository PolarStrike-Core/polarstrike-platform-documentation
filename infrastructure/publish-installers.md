---
description: "Publish the signed Node and Indexer packages that Add Node and Add Indexer hand out, and withdraw a release you no longer want served."
tags: [Platform, Infrastructure, Releases]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Publish installer artifacts

Add Node and Add Indexer offer only releases that the Control Plane serves and whose publisher signature it verified. **Management** > **Software** > **Installer artifacts** lists those releases and publishes new ones. Until a release is published, the table shows **No releases published** with "Nothing is published yet, so Add Node and Add Indexer have no installer to hand out."

## Before you begin

- `updates:read` to open **Software**, `releases:read` to see **Installer artifacts**, and `releases:manage` to publish or yank a release. See [Permissions](../reference/permissions.md).
- The package file from your PolarStrike release, its publisher manifest (`.json`) and its publisher signature (`.sig`). See [Download a release](https://polarstrike.com/docs/platform/deployment/downloads) on the PolarStrike website.

## Publish a release

1. Open **Management** > **Software** and go to **Installer artifacts**.
2. In the publish form, choose the **Artifact file**, the **Publisher manifest (.json)** and the **Publisher signature (.sig)**.
3. Check **Component**, **Version**, **OS**, **Arch**, **Channel** and **Format**.
4. Optional: enter **Notes (optional)**.
5. Select **Publish release**.

The release appears in **Published releases** with the status **Verified** when the Control Plane verified the publisher signature. A release shown as **Unverified · unavailable** is not offered to Add Node or Add Indexer.

{% hint style="info" %}
When the Control Plane has Cloud download access, **Release source** discovers new versions and mirrors their packages. **Available versions** lists what it found, and the status line shows **Last download cycle completed** after a successful cycle.
{% endhint %}

## Formats the enrollment sheets offer

| Operating system | Formats |
| --- | --- |
| Windows | MSI installer, ZIP archive |
| Linux | DEB package, RPM package, tar.gz archive |

Add Node offers a `node-suite` release only in the format you choose, and only when it is publisher-verified and not yanked.

## Withdraw a release

Select the release row, then **Yank**. The Control Plane stops serving the release, and the identity stays withdrawn. Hosts that already installed it keep running.

## Errors

| Code | Meaning |
| --- | --- |
| `UPDATE_INVALID_SIGNATURE` | The publisher signature does not match the manifest. |
| `UPDATE_SIGNATURE_MALFORMED` | The signature file is not a valid signature. |
| `UPDATE_PUBLIC_KEY_MISSING` | The Control Plane has no trusted publisher key to verify with. |

## Next steps

- [Enroll an Indexer](enroll-an-indexer.md)
- [Enroll a Node](enroll-a-node.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
