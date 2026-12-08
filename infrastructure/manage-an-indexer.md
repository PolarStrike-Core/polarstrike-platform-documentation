---
description: "Find an Indexer, read its health, place Indexes on it, change its policy, drain or resume ingestion, and decommission it."
tags: [Platform, Infrastructure, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Manage an Indexer

**Infrastructure**, **Indexers** lists the Atlas and Forecast Indexers of the tenant. An Indexer's page shows its health and load, the Indexes it holds and the one Indexer Policy it runs, and holds every action you can take on it.

| You want to | Read |
| --- | --- |
| Find an Indexer and read its state | [Find an Indexer](#find-an-indexer) |
| Read one Indexer's health and identity | [Open an Indexer's page](#open-an-indexers-page) |
| Route an Index's data to it | [Place Indexes](#place-indexes) |
| Change the policy it runs | [Change its policy](#change-its-policy) |
| Stop or restart ingestion | [Drain or resume ingestion](#drain-or-resume-ingestion) |
| Rename, update or retire it | [Act on an Indexer](#act-on-an-indexer) |

## Find an Indexer

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexers-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexers-list.webp" alt="The Indexers tab with an Atlas and a Forecast Indexer, their URL, status, version, storage, Indexes, ingest rate, query rate and last heartbeat"></picture><figcaption><p>The Indexers list</p></figcaption></figure>

Each row shows the owning **Product**, the Indexer's address, **Status**, **Version**, **Storage**, how many **Indexes** it holds, its **Ingest** and **Query rate**, and its **Last heartbeat**.

1. **Product**: shows only the Indexers of Atlas, of Forecast, or those that still need an owner.
2. **Status**: shows only Indexers in the states you pick, such as Online, Degraded, Draining, Offline, Revoked or Decommissioned.
3. **Decommissioned records**: switches to the Indexers you decommissioned. **Active inventory** switches back.
4. **Add Indexer**: enrolls a new one. See [Enroll an Indexer](enroll-an-indexer.md).
5. **Indexer name**: opens the Indexer's page.

An Indexer without an owner shows **Needs classification** and **Assign product** in its row. Select it, choose the product in **Assign Indexer product** and confirm. The Indexer keeps its identity and stored data. It cannot be opened until it has an owner.

## Open an Indexer's page

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-page.webp" alt="An Atlas Indexer's page with its health, ingest, query rate, storage, Indexes and heartbeat, the list of its sections and the Indexer actions menu"></picture><figcaption><p>An Indexer's page</p></figcaption></figure>

1. **Indexer actions**: every action on this Indexer. See [Act on an Indexer](#act-on-an-indexer).
2. **Health**: **Healthy**, **Degraded**, **Unknown** or **Unavailable**. It reads **Degraded** when the host's processor or memory use reaches 75 percent. **Ingest**, **Query rate**, **Storage** and **Indexes** follow.
3. **Heartbeat**: **Live** while the Indexer reports on time, **Not current** when its reports are late, **Never** before the first one.
4. **Product indexes**: one of the page's sections, listed below.

| Section | What it holds |
| --- | --- |
| **Indexes** | The Indexes placed on this Indexer, and **Assign an Index**. |
| **Product indexes** | Every Index of the owning product, and whether it is placed here. |
| **Policy** | The one Indexer Policy it runs, whether it applied it, and the ingestion controls. |
| **Network** | Its network interfaces, and the addresses where it accepts connections. |
| **Monitoring** | Live runtime and certificate measurements, and maintenance. |
| **Security** | Enrollment, identity and revocation events. |
| **Identity** | Its certificate and trust state. |

## Place Indexes

In **Indexes**, choose one of the owning product's Indexes under **Assign an Index** and select **Assign**. The Index's new data goes to this Indexer. **Product indexes** shows where each Index is placed and its retention.

## Change its policy

In **Policy**, select **Change policy**. Choose a published Indexer Policy, or **Inherit from groups and tenant defaults** to let its groups decide. **Edit host overrides** keeps settings that only this host needs, such as a path; without any, every setting comes from the policy. See [Publish an Indexer Policy](publish-an-indexer-policy.md).

## Drain or resume ingestion

In **Policy**, under **Ingestion controls**:

1. Select **Request drain**. The Indexer finishes the data it accepted, stops taking new data and confirms when it is done.
2. Select **Request resume** to open ingestion again.

Each request is listed with its outcome. **Read receipt** shows what the Indexer confirmed. An Indexer that does not support drain and resume says so.

## Act on an Indexer

**Indexer actions** holds:

| Action | What it does |
| --- | --- |
| **Rename** | Changes the display name only. Identity, data and policy stay. |
| **Update…** | Updates the Indexer to a published version. See [Update Nodes, Indexers and the Control Plane](update-software.md). |
| **Ingestion controls** | Opens the drain and resume controls. |
| **Rotate storage key** | Replaces the key that encrypts the Indexer's stored data. |
| **View audit in Discover** | Opens the Indexer's audit records in Discover. |
| **Decommission** | Removes the Indexer from the active inventory. |

Before you decommission an Indexer, revoke its identity under **Identity**, place its Indexes on another Indexer, and let its commands and policy rollouts finish. Then select **Decommission** and type the Indexer's name to confirm; for several Indexers, type `DECOMMISSION`. Recovery keys, command history and observations are kept.

{% hint style="warning" %}
Decommissioning does not stop the host or erase its stored data. Wipe the host yourself when you retire it.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| See Indexers | `indexers:read` |
| Rename, assign the owner, place Indexes, decommission | `indexers:manage` |
| Change the policy or host overrides | `indexers:configure` |
| Drain and resume ingestion | `indexers:drain` |
| Revoke or renew its identity | `indexers:identity:manage` |
| Rotate the storage key | `indexers:storage_key:rotate` |
| Request an integrity check or a restore | `indexers:verify`, `indexers:restore` |
| Update it | `updates:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The Indexer shows **Needs classification** | It enrolled without an owning product. | Select **Assign product** in its row. |
| "Assign a product to this Indexer before placing an index on it." | The Indexer has no owner yet. | Assign the product first. |
| **Decommission** cannot be selected | Its identity is not revoked, or its Indexes, commands or rollouts are not settled. The tooltip says which. | Settle them, then try again. |
| "The indexer has not reported support for durable drain and resume." | The Indexer runs a version without drain and resume. | Update the Indexer. |
| "Switch to this Indexer's tenant to change its storage key." | You opened the Indexer from another tenant. | Switch to its tenant, then rotate the key. |

## Next steps

- [Publish an Indexer Policy](publish-an-indexer-policy.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Manage install and uninstall tokens](manage-tokens.md)
