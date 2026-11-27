---
description: "Follow background jobs such as enrollment, updates and imports, read their events and artifacts, queue a job, and cancel a waiting one."
tags: [Platform, Administration, Jobs]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Monitor background jobs

**Management** > **Jobs** lists background jobs, such as enrollment, updates and imports, with their status and event history. It also shows the supervised Control Plane background workers.

## Before you begin

- `jobs:read` in the scope you view, `jobs:manage` to queue or cancel a job, and `jobs:cross_realm` for jobs of other realms. Background workers need platform `monitoring:read`. See [Permissions](../reference/permissions.md).

## Read the jobs table

1. Open **Management** > **Jobs** and choose **Current tenant** or **Platform**.
2. Filter by status: `queued`, `running`, `paused`, `succeeded`, `failed` or `cancelled`, or search the page.
3. Page with **Newer jobs**, **Older jobs** and **Latest jobs**. Filters apply to the current page.

The table shows each job's **Type**, **Tenant**, **Status**, **Progress**, **Created** and **Finished** time. Select a row to open its detail panel, with **Events** and **Artifacts**. Select **Download** to save an artifact.

## Queue a job

1. Select **New job**.
2. Choose the **Job type**, for example **Rematerialize content packs** (`content_packs.rematerialize`).
3. Enter the **Target tenant ID** and the job's own parameters.
4. Set **Priority** (High, Normal or Low), **Attempts** (1 to 20) and **Run in (s)**.
5. Select **Queue job**.

## Cancel a waiting job

Open a `queued` or `paused` job and select **Cancel job**, then confirm. Effects completed by earlier attempts remain recorded. A running job cannot be cancelled.

## Background workers

**Background workers** lists each Control Plane worker with its **Status**, **Cadence**, **Ticks**, **Failures**, **Last success** and **Last error**.

## Errors

| Code | Meaning |
| --- | --- |
| `JOB_QUOTA_EXCEEDED` | Too many jobs are queued. Wait for some to finish. |
| `CONFLICT` "job cannot be cancelled from status '{status}'" | Only a queued or paused job can be cancelled. |
| `FORBIDDEN` | You lack job access in this scope. |

## Next steps

- [Update Nodes, Indexers and the Control Plane](../infrastructure/update-software.md)
- [Content packs on the platform](content-packs.md)
- [Review the audit trail](review-the-audit-trail.md)
