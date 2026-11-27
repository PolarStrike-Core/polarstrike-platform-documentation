---
description: "Read an Indexer's health, place Indexes on it, change its policy, drain or resume ingestion, and decommission it."
tags: [Platform, Infrastructure, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage an Indexer

**Infrastructure** > **Indexers** lists the Indexers of the realm with their owning **Product**, **Status**, **Version**, **Storage**, number of **Indexes**, **Ingest**, **Query rate** and **Last heartbeat**. Selecting a row opens the Indexer detail page.

## Before you begin

- `indexers:read` to view Indexers and `indexers:manage` to change one. Some actions need their own permission, listed in [Actions and permissions](#actions-and-permissions). See [Permissions](../reference/permissions.md).
- An enrolled Indexer. See [Enroll an Indexer](enroll-an-indexer.md).

## Read the detail page

The summary tiles show **Health** (**Healthy**, **Degraded**, **Unknown** or **Unavailable**), **Ingest**, **Query rate**, **Storage**, **Indexes** and **Heartbeat** (**Live**, **Not current** or **Never**). Health reads **Degraded** when CPU or memory use reaches 75 percent.

The **Status** filter of the list offers Online, Degraded, Starting, Draining, Offline, Unknown, Unenrolled, Disabled, Revoked and Decommissioned.

## Assign the owning product

An Indexer without an owner shows **Needs classification** and an **Assign product** button. Select it, choose the product in **Assign Indexer product**, and select **Assign permanently**. The Indexer keeps its identity and stored data. You cannot open the Indexer until it has an owner.

## Place Indexes

In the **Indexes** section, choose one of the owning product's Indexes and select **Assign**. The read-only **{Product} indexes** table shows where each Index is placed and its retention.

## Change the policy

Under **Configuration**, select **Change policy** and choose **Inherit from groups and tenant defaults** or a published Indexer Policy. **Edit host overrides** holds values specific to this host. See [Publish an Indexer Policy](publish-an-indexer-policy.md).

## Actions and permissions

| Action | Where | Permission |
| --- | --- | --- |
| **Request drain**, **Request resume** | **Configuration** > **Ingestion controls** | `indexers:drain` |
| **Change policy** | **Configuration** | `indexers:configure` |
| **Revoke identity** | **Identity & certificate** | `indexers:identity:manage` |
| **Rotate storage key** | **Lifecycle controls** | `indexers:storage_key:rotate` |
| **Request integrity audit** | **Monitoring** > **Indexer maintenance** | `indexers:verify` |
| **Request restore** | **Monitoring** > **Indexer maintenance** | `indexers:restore` |
| **Update…** | **Lifecycle controls** | `updates:manage` |
| **Rename**, **Decommission** | **Lifecycle controls** | `indexers:manage` |

## Decommission the Indexer

Before you decommission an Indexer, revoke its identity, reassign its Index placements and resolve its commands and policy rollouts.

1. Select **Decommission**. The dialog **Decommission indexer(s)** opens.
2. Type the Indexer name, or `DECOMMISSION` when you decommission several, and confirm.

**Decommissioned records** on the list shows decommissioned Indexers.

{% hint style="warning" %}
Decommissioning does not stop the host or erase its stored data. Wipe the host separately when you retire it.
{% endhint %}

## Errors

| Code | Meaning |
| --- | --- |
| `INDEXER_404` | The Indexer does not exist in this realm. |
| `INDEXER_NOT_ENROLLED` | The Indexer has not completed enrollment. |
| `INDEXER_UNAVAILABLE` | The Indexer did not answer. |
| `INDEXER_CAPABILITY_001` | The Indexer version does not support the requested operation. |

## Next steps

- [Publish an Indexer Policy](publish-an-indexer-policy.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Cross-product features](../cross-product-features.md)
