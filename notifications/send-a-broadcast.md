---
description: "Compose a broadcast notification, preview it as readers will see it, send it to the whole tenant, chosen users or roles, and retract it."
tags: [Platform, Notifications, Broadcasts]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Send a broadcast

A broadcast is a notification you write yourself and send to everyone in the tenant, to chosen users or to the holders of chosen roles. It arrives in the bell and the notification center as an **Announcement**, and by email to readers whose preferences allow it. A broadcast is sent at once and cannot be edited after sending.

## Before you begin

- `notifications:broadcast` to open **Broadcasts** and send. Without it, the page shows **You cannot send broadcasts**. See [Permissions](../reference/permissions.md).
- `notifications:compose` to upload a hero or block image. See [Permissions](../reference/permissions.md).
- The tenant selected in the scope selector. See [Switch realm or platform scope](../realms/switch-scope.md).

## Compose the broadcast

1. Open the notification center and select **Broadcasts**, then **New broadcast**.
2. Under **Headline**, choose the **Tone** and the **Severity**. Severity decides who is also emailed, through each reader's minimum severity preference.
3. Enter the **Eyebrow** (up to 60 characters, for example `Platform | Maintenance`), the **Headline** (up to 140) and the **Summary** (up to 280). The summary is the preview in the bell and the email preheader.
4. Optional: select **Add hero image** and enter its **Alt text**, or tick **Show a key figure beside the headline**.
5. Under **Body**, select **Add block** and choose **Heading**, **Text**, **Callout**, **Facts**, **Stats**, **Chart**, **Image**, **Table**, **Timeline**, **Quote** or **Divider**.
6. Under **Buttons**, add up to six. For each, set the label, the **Style** and **What it does**: **Open a console page**, **Open an external link**, **Acknowledge**, **Dismiss** or **Snooze**.
7. Under **Audience and expiry**, choose **Everyone**, **Specific users** or **Roles**, and set **Expires**, or **No expiry**.

The **Live preview** shows the notification exactly as readers will see it.

## Send it

1. Select **Review and send**. With errors, the Console lists them under "{n} problems to fix before sending".
2. Read **Send this broadcast?** and select **Send broadcast**.

The Console shows **Broadcast sent**, and the broadcast appears in the **Broadcasts** list as **Active**.

## Limits

| Limit | Value |
| --- | --- |
| Specific users | Up to 500 |
| Roles | Up to 20, reaching at most 1000 people |
| Expiry | At least 5 minutes and at most 365 days ahead |
| Images | PNG, JPEG or WebP, up to 2 MB and 4096 pixels per side. SVG is refused. |
| Buttons with the audience Everyone | **Acknowledge**, **Dismiss** and **Snooze** are not available |

## Retract a broadcast

On **Broadcasts**, select **Retract** on an active broadcast and confirm with **Retract broadcast**. It leaves the feed of its audience. Readers who already received an email copy keep it. A retracted or expired broadcast cannot be retracted again.

{% hint style="warning" %}
Retracting cannot be undone, and it does not recall emails already delivered.
{% endhint %}

## Errors

| Code | Meaning |
| --- | --- |
| `NOTIFICATION_ASSET_TOO_LARGE` | The image is larger than 2 MB. |
| `NOTIFICATION_ASSET_UNSUPPORTED` | The image is not PNG, JPEG or WebP. |
| `NOTIFICATION_ASSET_INVALID` | The image is empty, truncated or larger than 4096 pixels. |
| `NOTIFICATION_BROADCAST_COMMAND_REFUSED` | A broadcast cannot carry a command button. |
| `NOTIFICATION_ROLE_AUDIENCE_UNRESOLVED` | A chosen role could not be resolved to people. |
| `FORBIDDEN` on image upload | You hold `notifications:broadcast` but not `notifications:compose`. |

## Next steps

- [Read and manage notifications](notification-center.md)
- [Rich notification content](../reference/rich-notifications.md)
- [Set your notification preferences](notification-preferences.md)
