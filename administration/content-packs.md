---
description: "Where content packs live on the platform, the setting that allows only signed packs, the job that rebuilds their Detection Rules, and why a pack's items cannot be edited directly."
tags: [Platform, Administration, Packs]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Content packs on the platform

A content pack bundles the pipelines, Data Views, Detection Rules, lookups, macros, dashboards and reports for a source or a use case. Atlas installs and runs packs under **Atlas**, **Packs**, with the tabs **Catalog**, **Installed** and **Trust**. The platform adds three things: a setting that allows only signed packs, a job that rebuilds the Detection Rules of installed packs, and a guard on the items a pack manages.

## Before you begin

- Atlas licensed. See [Licensing states](../concepts/licensing-states.md).

## Packs in a new tenant

Every tenant starts with the Atlas essentials pack installed. The Atlas catalog offers packs for common sources, such as Windows event logs, Linux audit records, cloud audit trails, identity provider logs and network sensors, and starter apps that bring dashboards and reports across sources. Frontier also provides a pack of AI and LLM attack detections, whose Detection Rules start turned off. See the [Atlas documentation](/docs/atlas/README.md).

## Require signed packs

The scoped setting **Require signed packs** decides whether Atlas installs only packs whose publisher signature it verified. It is off by default, and can be set for every tenant or for one tenant. See [Override a setting with Scoped Settings](scoped-settings.md).

{% hint style="danger" %}
Turn on **Require signed packs** in tenants where only publisher-signed content may run. An unsigned pack can add Detection Rules and pipelines that process every event of its source.
{% endhint %}

## Rebuild the Detection Rules of packs

The job **Rematerialize content packs** creates the Detection Rules of installed packs again, and removes the rules of packs that were removed. It takes no values. Queue it from **Administration**, **Jobs**, **New job**. See [Monitor background jobs](monitor-jobs.md#queue-a-job).

## Items a pack manages

An item that an installed pack manages, such as a Detection Rule or a Data View, cannot be changed directly. Only installing, upgrading, rolling back or removing the pack changes it. To change such an item, duplicate it and edit the copy you own.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Packs** | `packs:read` |
| Install, upgrade or remove a pack | `packs:manage` |
| Set **Require signed packs** | `settings:update` |
| Queue the rebuild job | `jobs:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A Detection Rule or Data View refuses your change | An installed pack manages it. | Duplicate it and edit the copy, or change the pack. |
| A pack cannot be installed in one tenant | **Require signed packs** is on there and the pack is not signed. | Install a signed version, or ask why the setting is on. |
| The Detection Rules of a pack are missing | They were not rebuilt after a change. | Queue **Rematerialize content packs**. |

## Next steps

- [Atlas documentation](/docs/atlas/README.md)
- [Getting started](../getting-started.md)
- [Cross-product features](../cross-product-features.md)
