---
description: "Follow the background jobs of a tenant or of the platform, queue a job, cancel one that waits, and check the Control Plane's background workers."
tags: [Platform, Administration, Jobs]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Monitor background jobs

**Administration**, **Jobs** lists the background jobs, such as enrollments, updates and imports, with their status and history. Its **Background workers** tab shows the workers the Control Plane runs on its own.

## Read the jobs

<figure><picture><source srcset="../.gitbook/assets/platform-ops-jobs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-jobs.webp" alt="The Jobs page listing background jobs with their type, tenant, status, progress, creation and finish time"></picture><figcaption><p>Jobs</p></figcaption></figure>

Each row shows the job's **Type**, **Tenant**, **Status**, **Progress**, and when it was **Created** and **Finished**.

1. **Background workers**: the workers of the Control Plane, with their status, how often they run, their failures, and their last success and last error.
2. **Scope**: shows the jobs of the **Current tenant**, of the **Platform**, or both.
3. **Status**: keeps the jobs that are queued, running, paused, succeeded, failed or cancelled.
4. **New job**: queues a job. See [Queue a job](#queue-a-job).

Select a job to open it. It shows its attempts, when it is scheduled, its events, and the files it produced, which you can download.

## Queue a job

<figure><picture><source srcset="../.gitbook/assets/platform-ops-new-job-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-new-job.webp" alt="The New job sheet with Rematerialize content packs chosen as the job type, its priority, attempts and start delay, and the Queue job button"></picture><figcaption><p>Queue a job</p></figcaption></figure>

1. **Job type**: the work to run, for example **Rematerialize content packs**. A job type that runs for the platform says so. A job for a tenant asks for the **Target tenant ID**, and some types ask for their own values below.
2. **Priority**: **High** or **Normal**.
3. **Attempts**: how often a worker tries after a failure, from 1 to 20.
4. **Start in (seconds)**: postpones the first attempt.
5. **Queue job**: queues the job.

## Cancel a waiting job

Open a queued or paused job and select **Cancel job**, then confirm. What earlier attempts already did stays recorded. A running job cannot be cancelled.

## Who can do what

| You want to | Permission |
| --- | --- |
| See jobs in the scope you work in | `jobs:read` |
| Queue or cancel a job | `jobs:manage` |
| Queue or see jobs of other tenants | `jobs:cross_realm` |
| See background workers | `monitoring:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Select platform scope for this control-plane job." | That job type runs for the platform. | Switch to Platform administration, then queue it. |
| "Cross-tenant enqueue access is required for tenant work." | The job runs in another tenant. | Ask for access to other tenants' jobs, or queue it from that tenant. |
| "Enter a valid target tenant ID." | The tenant ID is not complete. | Copy it from tenant management. |
| **Cancel job** cannot be selected | The job is already running or finished. | Wait for it to finish. |
| "Job request awaiting confirmation" | The Console did not hear back after queuing. | Select **Check receipt** before you queue the job again. |

## Next steps

- [Update Nodes, Indexers and the Control Plane](../infrastructure/update-software.md)
- [Content packs on the platform](content-packs.md)
- [Review the audit trail](review-the-audit-trail.md)
