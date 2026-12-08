---
description: "Understand the license states a product can be in, what each one still allows, and how the Console tells you."
tags: [Platform, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Licensing states

A License grants products, their features and their limits to the whole deployment. Every tenant shares it. The Control Plane works out a state for each product from the License it holds and the usage it measures, and the state decides what that product still lets people do. Retained data is never deleted in any state.

A product leaves **Active** in one of two ways: its term ends, or its usage stays over the licensed limit.

1. **Active.** Everything works.
2. **Grace.** The term ended. Everything still works until the grace window closes.
3. **Expired.** The grace window closed. Reading the product's data is restricted. Collection, retention and recovery go on.

1. **Active.** Usage is within the License.
2. **Read-only.** Usage went over the License. You can still search, view and export, and data keeps arriving, but changes wait until a License that covers the usage is applied or the days over the limit age out.
3. **Locked.** The overuse went on. The product's pages are locked. License management and local sign-in stay open, so you can fix it.

## Product states

The states appear on the Licensing page. See [Import a license](../administration/import-a-license.md).

| State | What still works |
| --- | --- |
| **Active** | Everything. |
| **Grace** | Everything, until the grace window ends. The page says when. |
| **Expired** | Collection, retention and recovery. Reading product data is restricted. |
| **Read-only** | Search, view, export, ingestion and inline protection. Changes are paused. |
| **Locked** | License management and local sign-in. The product's pages are locked. |
| **Not licensed** | Nothing in that product: the License does not include it. |

## The built-in trial

A new deployment starts with a built-in trial of the products, so you can set it up before a License arrives. The Licensing page then reads **Built-in trial**, later **Trial grace period** and finally **Trial expired**. Import or activate the License issued to your organization before the trial ends. See [Import a license](../administration/import-a-license.md).

## How the Console tells you

A strip under the top bar shows the single worst licensing condition, with **Review licensing**. A healthy deployment shows no strip.

| The strip says | Why |
| --- | --- |
| **Trial license: N days remaining** | The built-in trial is running. |
| **Trial license is in its grace window** | The trial ended; everything still works for a while. |
| **Trial and grace window have expired** | The trial and its grace window are over. |
| *Product* **is in the license grace window** | That product's term ended. |
| **Read-only: your license is exceeded for** *meter* | That product used more than the License allows. |
| *Product* **has passed the license grace window** | That product is expired. |
| The product is locked by its License | That product is locked. |
| **License tamper suspected** | The clock went backwards, or the installation no longer matches the one the License was issued to. |
| **Licensing status unavailable** | The Console could not read the current License and usage. |
| **Licensing state unavailable** | The Control Plane cannot confirm the License right now. Licensed work pauses; license administration stays open. |
| **Licensing enforcement is not armed** | This deployment does not enforce the License, so every product is reachable. |

The product switcher marks each product with the same condition, for example **Grace period**, **License expired**, **Read-only**, **Locked** or **Not licensed**. Opening a product that is locked, not licensed, not installed or whose License cannot be confirmed shows a lock screen in place of its pages, for example **Atlas is locked** or **Atlas is not licensed**. **Grace**, **Read-only** and **Expired** never lock the screen. Management and Infrastructure are never locked this way. See [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md).

## What a License measures

A License limits only what is billed:

| Product | Measured |
| --- | --- |
| Atlas | Data taken in per day |
| Frontier | Data taken in per day |
| Keystone | Cryptographic assets tracked |
| Forecast | Indicators tracked and feeds configured |
| Polaris | AI analyses per day |

Nodes, Indexers, users, scan targets and repositories are never limited. Some limits refuse the next item once they are reached, for example a new Forecast feed. Data taken in and AI analyses are never refused: going over them leads to **Read-only** instead.

## Next steps

- [Import a license](../administration/import-a-license.md)
- [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md)
- [Console layout and navigation](console-layout.md)
