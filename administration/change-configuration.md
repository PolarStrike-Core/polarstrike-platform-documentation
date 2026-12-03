---
description: "Review and change the saved Control Plane configuration, live runtime settings, telemetry routes and the default application."
tags: [Platform, Administration, Configuration]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Change Control Plane configuration

**Management** > **Configuration** shows the saved configuration of the Control Plane deployment, the tenant Security Policy and telemetry routing. Some settings apply live. Others wait for a Control Plane restart. Secret fields show their provider reference, never the secret value.

## Before you begin

- Platform scope and `control_plane:read` to open the page, and `control_plane:manage` to save, reset or cancel. See [Switch realm or platform scope](../realms/switch-scope.md) and [Permissions](../reference/permissions.md).
- For the live sections, the tenant permissions they name: `settings:runtime:manage` for runtime settings, `telemetry:manage` for telemetry routes and `settings:update` for the default application. See [Permissions](../reference/permissions.md).

## Change saved settings

1. Open **Management** > **Configuration**.
2. Choose a section in the left navigation: **Operations**, **Network & Web**, **Identity & Access**, **Data & Query**, **Trust & PKI**, **Observability & Runtime** or **Console**.
3. Edit the fields. Each field's helper line shows its key and tags such as **changes require restart**, **applies without restart** or **secret reference**.
4. Select **Review {n} changes** in the control bar.
5. In **Review configuration changes**, read each change. It is tagged **Requires restart**, **Applies live** or **Removes unsupported override**, with the **Currently effective**, **Previously saved** and **Proposed** values.
6. Select **Save reviewed changes**.

Saving does not restart services. Each Control Plane instance reports when the changes take effect. A banner such as "{n} saved setting changes are waiting for this CP instance to restart." lists what still waits. To return a field to its default, select its reset button, **Reset to default (clear override)**.

{% hint style="warning" %}
Settings tagged **Requires restart** take effect only after you restart each Control Plane instance. Plan the restart before you save.
{% endhint %}

## Change live runtime settings

Under **Operations** > **Runtime settings**, set **Log level**, **Request timeout seconds**, **Event retention days** and **Audit retention days** for the selected tenant, then select **Save changes** in the controls above the page. These apply without a restart.

## Route platform Telemetry

Under **Operations** > **Platform telemetry routes**, select **Add route**. Enter **Name**, **Priority (low = first)**, **Minimum severity** and **Match stream or index**, then choose the **Destination**: **Assigned Indexer primary**, **Syslog (external SIEM)** or **Local file spool**. For Syslog, enter **Host**, **Port**, **Protocol** and **Format**, and keep **Verify the server certificate** on with TLS.

## Choose the default application

Under **Console** > **Default application**, choose where users land after signing in, and whose brand themes the sign-in page. **Automatic** picks the first licensed product alphabetically. Select **Save changes**.

## If a save is unconfirmed

When a save's outcome is unknown, the page shows "Configuration save outcome awaiting confirmation." Select **Check saved result**. To stop a delayed save, select **Cancel uncommitted save**. If it already committed, its receipt is returned and the saved settings are kept.

## Errors

| Code or message | Meaning |
| --- | --- |
| `CONFLICT` "platform configuration or instance defaults changed; reload before saving" | Someone saved a newer configuration. Select **Discard changes** and review the current values. |
| `VALIDATION_001` "configuration key is unknown or file-only" | The key cannot be edited from the Console. Change it in the configuration file on the Control Plane host. |

## Next steps

- [Set the tenant Security Policy](set-the-security-policy.md)
- [Override a setting with Scoped Settings](scoped-settings.md)
- [Add a Control Plane replica](../infrastructure/add-a-replica.md)
