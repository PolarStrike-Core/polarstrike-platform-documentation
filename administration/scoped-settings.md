---
description: "Override a platform setting for every tenant or for one tenant with Scoped Settings, review an override and its history, and return to the inherited value."
tags: [Platform, Administration, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Override a setting with Scoped Settings

**Platform settings**, **Scoped Settings** holds the overrides of platform settings: a value for every tenant, or for one tenant. A setting without an override inherits its value from the wider scope, and in the end from the component's own default.

## Set a scoped value

<figure><picture><source srcset="../.gitbook/assets/platform-ops-scoped-setting-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-scoped-setting.webp" alt="The Set scoped value sheet with Require signed packs chosen, its scope, the Review target button, the new value, the reason and the Save reviewed value button"></picture><figcaption><p>Set a scoped value</p></figcaption></figure>

Open **Scoped Settings** and select **Set scoped value**.

1. **Setting**: the setting to override, for example **Require signed packs**. Its description appears below it.
2. **Scope**: **Global | all tenants** for every tenant without its own override, or **One tenant**. For one tenant, enter its **Tenant ID**, as tenant management shows it.
3. **Review target**: shows the override that exists for that target now, or that none exists. The sheet then reads **Create override** or **Replace reviewed override**.
4. **New value**: the value to store.
5. **Reason**: why you change it. It is kept in the change history.
6. **Save reviewed value**: saves the override.

The list shows each override with its **Setting**, **Owner**, **Value** and **Updated** time. A sensitive value shows **Sensitive | hidden**.

## Review or reset an override

1. Select the override in the list. It shows its **Key**, **Owner**, **Stored value**, when it was **Updated**, and which component it is **Consumed by**, with its **Change history**.
2. Select **Change value** to replace it, or **Reset to inherited value** to remove it.
3. To reset, read the **Reviewed override**, add an optional reason, and select **Reset reviewed override**.

After a reset, the tenant uses the global override, or the component's default when no global override exists. The change history stays.

## Who can do what

| You want to | Permission |
| --- | --- |
| See Scoped Settings | `settings:read` |
| Set or reset a value | `settings:update` |
| Set a value for another tenant | `settings:cross_realm` and `realms:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Select an allowed scope and a valid target tenant ID." | The tenant ID is not complete, or that scope is not allowed for the setting. | Copy the tenant ID from tenant management, or choose another scope. |
| "The stored override changed after this review." | Someone changed it after you reviewed it. | Select **Review target** again before you save. |
| "Configuration access does not cover this target." | You cannot change settings in that tenant. | Ask a platform administrator. |
| "Enter a new sensitive value; the masked value cannot be reused." | A sensitive value is never shown again. | Type the full new value. |

## Next steps

- [Change Control Plane configuration](change-configuration.md)
- [Content packs on the platform](content-packs.md)
- [Review the audit trail](review-the-audit-trail.md)
