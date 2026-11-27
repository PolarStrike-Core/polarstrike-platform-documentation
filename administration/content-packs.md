---
description: "Understand where content packs live on the platform, which platform settings and jobs act on them, and the error a pack-managed item returns."
tags: [Platform, Administration, Packs]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Content packs on the platform

A content pack bundles the pipelines, Data Views, Detection Rules, lookups, macros, dashboards and reports for a source or a use case. Atlas installs and runs packs, on **Atlas** > **Packs** with the tabs **Catalog**, **Installed** and **Trust**. The platform adds a signing policy, a maintenance job and a guard on pack-managed items.

## Before you begin

- Atlas licensed, and `packs:read` to open **Packs**, `packs:manage` to install or upgrade a pack. See [Licensing states](../concepts/licensing-states.md) and [Permissions](../reference/permissions.md).
- `settings:update` to set the signing policy, and `jobs:manage` to queue the maintenance job. See [Permissions](../reference/permissions.md).

## Packs in a new realm

Every realm starts with the pack `atlas-essentials` installed. The Atlas catalog offers 68 packs, for example:

| Pack | Version | Covers |
| --- | --- | --- |
| `windows-security-ingest` | 1.7.2 | Windows Event Log collected by a collector Node |
| `linux-auditd` | 1.5.3 | Linux kernel audit records from `/var/log/audit/audit.log` |
| `okta-system` | 1.5.1 | Okta System Log for identity threat detection |
| `aws-cloudtrail` | 1.5.1 | AWS CloudTrail records received over a TCP listener |
| `suricata-eve` | 1.5.3 | Suricata EVE JSON tailed from `eve.json` by a collector Node |
| `soc-starter-app` | 1.4.2 | Cross-source SOC starter, including collection health for every installed source |
| `ai-llm-security-app` | 1.3.3 | Detections, dashboards and reports for Frontier gateway Telemetry |

Frontier also provides the content pack **AI/LLM Attack Detection Pack** 1.0.0, which Atlas turns into an Atlas pack whose Detection Rules start disabled.

## Require signed packs

The scoped setting `packs.require_signed`, labelled **Require signed packs**, decides whether Atlas installs only packs whose signature it verified. It is off by default and can be set for every tenant or one tenant. See [Override a setting with Scoped Settings](scoped-settings.md).

{% hint style="danger" %}
Turn on **Require signed packs** in tenants where only publisher-signed content may run. An unsigned pack can add Detection Rules and pipelines that process every event of its source.
{% endhint %}

## Rematerialize content packs

The job type `content_packs.rematerialize`, labelled **Rematerialize content packs**, runs the content pack materializer once: it creates the Detection Rules of installed packs again and removes the rules of packs that were uninstalled. It takes no parameters. Queue it from **Management** > **Jobs** > **New job**. See [Monitor background jobs](monitor-jobs.md).

## Pack-managed items

An item that an installed pack manages, such as a Detection Rule or a Data View, cannot be changed directly. The Control Plane refuses the change with `PACK_MANAGED_ASSET`: only installing, upgrading, rolling back or removing that pack changes it. To customize the item, duplicate it and edit the copy you own.

## Related

- [Atlas documentation](/docs/atlas)
- [Getting started](../getting-started.md)
- [Cross-product features](../cross-product-features.md)
