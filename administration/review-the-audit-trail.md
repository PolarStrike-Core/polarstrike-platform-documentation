---
description: "Find who changed what: the change history on an object, the audit trail of a user, and the full audit Index in Atlas Discover."
tags: [Platform, Administration, Audit]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review the audit trail

The Control Plane audits every state-changing request made with a signed-in session, and records specific events such as Security Policy changes. The database is the source of record. The audit records are also delivered to the Atlas Index `audit`, where you search them with StrikeQL.

## Before you begin

- `audit:read` for any audit route. See [Permissions](../reference/permissions.md).
- For the full trail, Atlas licensed, an Atlas Indexer that holds the `audit` Index, and `discover:read`. See [Enroll an Indexer](../infrastructure/enroll-an-indexer.md).

## What a record holds

| Field in the `audit` Index | Holds |
| --- | --- |
| `event.action` | `http.{METHOD}` for a request, or a named event |
| `event.outcome` | The outcome of the action |
| `actor.type`, `actor.id`, `actor.display_name` | Who acted |
| `resource.type`, `resource.id` | The resource, taken from the request path for a request |
| `http.request_id` | The request ID, also shown in the change history |
| `audit.integrity_hash`, `audit.previous_hash` | The hash chain that links each record to the previous one |

Named events include `security_policy.update`, `secret.created`, `secret.rotated`, `secret.revoked`, `smtp.settings.update`, `job.enqueue`, `setting.scoped.set` and `control_plane.configuration_updated`.

## Read the change history of an object

A Node Policy shows its change history. The table lists **When**, **Actor**, **Action**, **Result** and **Request** for each change. **Open full audit trail in Discover** opens the complete record.

## Read a user's activity

Open the user's detail page and select **View audit trail** under **Audit**. Atlas Discover opens with a query on the user's ID. See [Manage a user account](../identity/manage-a-user.md).

## Search the audit Index

In Atlas Discover, search the `audit` Index. For example, this query lists the changes to the tenant Security Policy:

{% code title="Security Policy changes" %}
```strikeql
from index=audit event.action = "security_policy.update"
| table @timestamp, actor.display_name, event.outcome
```
{% endcode %}

See the [StrikeQL quickstart](/docs/strikeql/guides/getting-started.md) for the query language.

## Retention

**Audit retention days** in **Management** > **Configuration** > **Operations** > **Runtime settings** sets how long audit records are kept. The default is 90 days. See [Change Control Plane configuration](change-configuration.md).

## Next steps

- [Manage a user account](../identity/manage-a-user.md)
- [Run an access review](../identity/run-an-access-review.md)
- [Change Control Plane configuration](change-configuration.md)
