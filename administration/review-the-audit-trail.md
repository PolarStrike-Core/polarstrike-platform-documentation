---
description: "Find who changed what: the change history of a record, the audit trail of a user, the questions asked of Vela, and the full audit Index in Atlas Discover."
tags: [Platform, Administration, Audit]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Review the audit trail

The Control Plane records every change made with a signed-in session, and named events such as a Security Policy change, a secret rotation or a job that was queued. Each record links to the one before it, so a removed or altered record shows. The records are also delivered to the Atlas Index named audit, where you search them in Discover.

| You want to | Read |
| --- | --- |
| See who changed one record | [Read a record's change history](#read-a-records-change-history) |
| See what one person did | [Read a user's activity](#read-a-users-activity) |
| Search every record | [Search the audit Index](#search-the-audit-index) |
| See the questions asked of Vela | [Review Vela runs](#review-vela-runs) |

## Before you begin

- For the full trail, Atlas licensed and an Atlas Indexer that holds the audit Index. See [Enroll an Indexer](../infrastructure/enroll-an-indexer.md).

## Read a record's change history

A record with a **Change history**, such as a Node Policy, lists each change with **When** it happened, the **Actor**, the **Action** and its **Result**. **Open full audit trail in Discover** opens every record of it in Atlas Discover.

## Read a user's activity

Open the user's page and select **View audit trail** under **User audit trail**. Atlas Discover opens with the records of that user. See [Manage a user account](../identity/manage-a-user.md).

## Search the audit Index

In Atlas Discover, choose the audit Index. Each record holds who acted, the action, its outcome, the record it changed, and when. Filter by the actor or the action to follow one person or one kind of change. See the [StrikeQL quickstart](/docs/strikeql/guides/getting-started.md) for the query language.

## Review Vela runs

**Administration**, **Vela Audit** lists every question asked of Vela in the tenant. Select a run to see the answer, the tools Vela used, its citations and the changes it staged. **Show only this person's runs** keeps the runs of the person who asked it.

## Retention

**Audit retention** in **Tenant settings**, under **Runtime settings**, sets how many days audit records are kept. See [Change Control Plane configuration](change-configuration.md#change-a-tenants-settings).

## Who can do what

| You want to | Permission |
| --- | --- |
| Read change histories and audit records | `audit:read` |
| Search the audit Index in Discover | `discover:read` |
| Read every Vela run in the tenant | `vela:runs:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "No recorded changes" | Nothing changed yet, or the records are older than the retention period. | Check **Audit retention** in **Tenant settings**. |
| Discover finds no audit records | No Atlas Indexer holds the audit Index. | Place the audit Index on an Atlas Indexer. See [Manage an Indexer](../infrastructure/manage-an-indexer.md#place-indexes). |
| "Reading Vela runs requires the vela:runs:read permission in this realm." | You cannot read other people's Vela runs. | Ask an administrator. |

## Next steps

- [Manage a user account](../identity/manage-a-user.md)
- [Run an access review](../identity/run-an-access-review.md)
- [Change Control Plane configuration](change-configuration.md)
