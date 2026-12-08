---
description: "Find the cause of a License banner, a product lock screen or a License refusal, and restore access."
tags: [Platform, Troubleshooting, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Troubleshoot licensing locks

Find the banner, lock screen or message you see, then follow the fix. A License state never deletes retained data. See [Licensing states](../concepts/licensing-states.md).

Most fixes end with a new or renewed License: export a request file on **Licensing**, upload it in PolarStrike Cloud, and import the response file Cloud returns. See [Import a License](../administration/import-a-license.md).

| You want to | Read |
| --- | --- |
| Open a product that shows a lock screen | [Lock screens](#lock-screens) |
| Understand a banner at the top of the Console | [Banners](#banners) |
| Understand an action the License refused | [Refusals](#refusals) |

## Lock screens

The lock screen names the product, for example **Atlas is locked**.

| You see | Why | What to do |
| --- | --- | --- |
| **is not licensed** after the product's name | No active License includes the product. | Activate or renew a License that includes it. |
| **is locked** after the product's name | A limit was passed for too long, and the product locked. | Select **Resolve licensing**, then import a License that covers the usage. Access returns at once. |
| **is unavailable** after the product's name | The Control Plane cannot confirm the License right now, or the product is licensed but not installed. | Open **Licensing** and read the **Enforcement** tab, or install the product. |
| **access could not be confirmed** after the product's name | The Console could not read the License state. | Select **Retry** in the panel. If it stays, open **Licensing**. |

## Banners

| You see | Why | What to do |
| --- | --- | --- |
| **Licensing state unavailable** | The Control Plane cannot confirm the License. Licensed actions pause, and **Licensing** stays available. | Open **Licensing** and try again. |
| **License tamper suspected** | The system clock moved backwards, or the License belongs to another installation. | Restore the system clock and the installation, then read the **Enforcement** tab. |
| **Read-only: your license is exceeded for** a product's usage | Usage passed a limit of the License. You can search, view and export; changes pause. Ingestion continues. | Import a License that covers the usage, or wait for the days over the limit to leave the License window. |
| **has passed the license grace window** after a product's name | The License expired and its grace window ended. Reading protected data is restricted. | Renew the License. |
| **is in the license grace window** after a product's name | The License expired. Everything keeps working until the grace window ends. | Renew the License before the grace window ends. |
| **Trial license:** and the days remaining | The built-in trial is running. | Activate your organization's License. |

## Refusals

| You see | Why | What to do |
| --- | --- | --- |
| **This feature is not in your license** | No active License includes the feature or product. | Add it to the License in PolarStrike Cloud, then import the response file. |
| **The license limit was reached** | Everything the License allows of something, such as feeds or Nodes, is already in use. | Free up capacity, or add more to the License. |
| Changes are refused while a product is read-only | The product's usage passed its License limit. | See the read-only banner above. |
| **The license was signed with an unknown key** | The file was issued for another environment, or this deployment does not trust the key yet. | On the **Documents** tab, select **Import signing-key manifest** with the manifest PolarStrike supplied, then import the file again. |
| "The response must verify before it can be applied." | The response file is not the answer to this installation's request, or it was changed. | Upload the request file unchanged in Cloud and import the file Cloud returns. |

## Next steps

- [Licensing states](../concepts/licensing-states.md)
- [Import a License](../administration/import-a-license.md)
- [Product activation](https://polarstrike.com/docs/platform/licensing) on the PolarStrike website
