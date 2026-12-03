---
description: "Understand the license states a product can be in, what each one allows, and how the Console signals them."
tags: [Platform, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Licensing states

A license document grants products, their features and their limits to a deployment. The Control Plane computes a state for each product from the documents it holds and the usage it meters. The state decides what the product's console and API allow. Retained data is never deleted in any state.

<figure><picture><source srcset="../.gitbook/assets/platform-license-states-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-license-states.svg" alt="Two ladders. As a license term ends, a product moves from Active to Grace to Expired. When usage exceeds the licensed limit, a product moves from Active to Read-only to Locked. Not licensed means no document entitles the product."></picture><figcaption><p>The two ways a product leaves the Active state.</p></figcaption></figure>

## Product states

**Management** > **Licensing** shows each product's state on the **Catalog** tab:

| State | Label | What it allows |
| --- | --- | --- |
| `active` | **Active** | Full function. |
| `grace` | **Grace** | The entitlement expired. Full function continues until the grace window ends. |
| `expired` | **Expired** | Grace has ended. Product data reads are restricted. Collection, retention and recovery continue. |
| `soft_locked` | **Read-only** | Usage exceeded the license. You can search and view. Changes are refused with `LICENSE_READ_ONLY` until a license covering the usage is applied or the violating days age out. Ingestion and inline protection continue. |
| `hard_locked` | **Locked** | A prolonged violation locked the product surface. License management and local sign-in remain available. |
| `unlicensed` | **Not licensed** | No document entitles the product. |

The catalog also flags installation mismatches: **Licensed but not installed: upgrade the binary or SKU to run it.**

## The built-in trial

A new deployment runs a 28-day trial of every product the license catalog offers. The Licensing header reads **Built-in trial**, then **Trial grace period** and **Trial expired**. During the trial, **Import license** reads **Upgrade license**.

## How the Console signals a state

The license banner under the top bar shows the worst condition, with **Review licensing**:

| Banner headline | Condition |
| --- | --- |
| **Licensing state unavailable** | The Control Plane cannot confirm licensing authority (`LICENSE_STATE_UNAVAILABLE` or `LICENSE_ESTATE_UNAVAILABLE`). |
| **Licensing status unavailable** | Current entitlements could not be read. |
| **License tamper suspected** | A clock rollback or an installation binding mismatch was detected. |
| **{products} is licence-locked** | A product is `hard_locked`. |
| **{products} has passed the license grace window** | A product is `expired`. |
| **Read-only: your license is exceeded for {meter}** | A product is `soft_locked`. |
| **{products} is in the license grace window** | A product is in `grace`. |
| **Trial license: N days remaining** | The built-in trial is running. |
| **Licensing enforcement is not armed** | Entitlements are not enforced on this deployment. |

A healthy deployment shows no banner. The app switcher badges each product with the same condition, and a product that is locked, not licensed or unavailable shows a lock screen instead of its pages. `grace` and `soft_locked` never lock the screen.

## Capacity meters

A license meters only what is billed:

| Product | Meter |
| --- | --- |
| Atlas | Daily ingest volume |
| Frontier | Daily ingest volume |
| Keystone | Cryptographic assets tracked |
| Forecast | Indicators tracked, configured feeds |
| Polaris | AI analyses per day |
| Breaker | Attack campaigns per month |

Nodes, Indexers, users, scan targets, repositories and intelligence objects are never limited. Some meters are admission meters: over the limit, the next item, such as a Forecast feed, is refused with `LICENSE_CAPACITY_EXHAUSTED`. Daily ingest volume and AI analyses never refuse data. Their violations feed the read-only ladder. The **Capacity** tab shows each meter, its window, its enforcement and its usage.

## Related

- [Import a license](../administration/import-a-license.md)
- [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md)
- [Product activation](https://polarstrike.com/docs/platform/licensing) on the PolarStrike website
