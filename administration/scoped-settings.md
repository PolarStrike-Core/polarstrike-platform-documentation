---
description: "Override a platform setting for one tenant, user or component, review its history, and reset it to the inherited value."
tags: [Platform, Administration, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Override a setting with Scoped Settings

**Management** > **Scoped Settings** holds per-tenant, per-user and per-component overrides of platform settings. A setting without an override inherits its value from the wider scope.

## Before you begin

- `settings:read` to open the page and `settings:update` to set or reset a value. Working on another tenant needs `realms:read` and `settings:cross_realm`. See [Permissions](../reference/permissions.md).

## Set a scoped value

1. Open **Management** > **Scoped Settings**. Choose **Current tenant** or **Platform**.
2. Select **Set scoped value**.
3. Choose the **Setting**, the **Scope** and, for a tenant scope, the **Tenant ID**.
4. Select **Review target**, then **Create override**, or **Replace reviewed override** when one exists.
5. Enter the **New value** and a **Reason**.
6. Select **Save reviewed value**.

For example, set `packs.require_signed` (**Require signed packs**, category Content packs, default `false`) to `true` for a tenant. Atlas then refuses to install a pack in that tenant unless its signature is verified.

The table shows each override with its **Setting**, **Owner**, **Value** and **Updated** time. A sensitive value shows **Sensitive · hidden**.

## Review and reset an override

1. Select the override row. The detail panel shows **Key**, **Owner**, **Stored value**, **Updated** and **Consumed by**, and the **Change history**.
2. Select **Reset to inherited value**.
3. Confirm with **Reset reviewed override**.

## Errors

| Code | Meaning |
| --- | --- |
| `VALIDATION_001` | The value does not match the setting's type or range. |
| `CONFLICT` | The override changed after you reviewed it. Review the target again. |
| `FORBIDDEN` | You lack `settings:update`, or cross-tenant access. |

## Next steps

- [Change Control Plane configuration](change-configuration.md)
- [Content packs on the platform](content-packs.md)
- [Review the audit trail](review-the-audit-trail.md)
