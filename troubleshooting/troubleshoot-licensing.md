---
description: "Find the cause of a license banner, a product lock screen or a license refusal, and restore access."
tags: [Platform, Troubleshooting, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Troubleshoot licensing locks

Find the banner, lock screen or code you see, then follow the fix. Retained data is never deleted by a license state. See [Licensing states](../concepts/licensing-states.md).

## Lock screens

| Screen | Cause | Fix |
| --- | --- | --- |
| **{Product} is not licensed** | No active license entitles the product. | Import a license that includes it. See [Import a license](../administration/import-a-license.md). |
| **{Product} is locked** | A prolonged violation hard-locked the product. | Select **Resolve licensing** and import a valid license. Access returns at once. |
| **{Product} is unavailable** | Licensing authority is unavailable, or the product is licensed but not installed. | Read the **Enforcement** tab, or install the product's components. |
| **{Product} access could not be confirmed** | The license state could not be read. | Select **Retry** in the error panel. |

## Banners

| Banner | Cause | Fix |
| --- | --- | --- |
| **Licensing state unavailable** | The Control Plane cannot confirm licensing authority. Licensed operations pause. License administration stays available. | Open **Management** > **Licensing** and select **Refresh status**. |
| **Licence tamper suspected** | A clock rollback or an installation binding mismatch. | Restore the system clock and the installation identity, then read the **Enforcement** tab. |
| **Read-only: your licence is exceeded for {meter}** | Usage exceeded a read-lock meter. You can search and view. Changes are refused with `LICENSE_READ_ONLY`. | Import or activate a license that covers the usage, or wait for the violating days to age out. |
| **{products} has passed the licence grace window** | The license expired and grace ended. | Import a renewed license. |
| **{products} is in the licence grace window** | The license expired. Full function continues until grace ends. | Import a renewed license before grace ends. |
| **Trial licence: N days remaining** | The built-in trial is running. | Import your organization license. |

## Refusals

| Code | Cause | Fix |
| --- | --- | --- |
| `FEATURE_NOT_LICENSED` | The feature or product is not in any active license. | Import a license that includes it. |
| `LICENSE_CAPACITY_EXHAUSTED` | An admission meter, such as the Node or Indexer limit, is used up. | Raise the limit or retire a component. |
| `LICENSE_READ_ONLY` | The product is read-only. | See the read-only banner above. |
| `VALIDATION_001` "entitlement product_key '{key}' is not licensable" | The license names a product this release does not offer. | Ask PolarStrike for a license without that product. |
| `LICENSE_UNKNOWN_SIGNING_KEY` | The document is signed with a key this deployment does not trust. | Select **Import signing-key manifest** on the **Enforcement** tab with the manifest PolarStrike supplied, then import again. |

## Related

- [Licensing states](../concepts/licensing-states.md)
- [Import a license](../administration/import-a-license.md)
- [Product activation](https://polarstrike.com/docs/platform/licensing) on the PolarStrike website
