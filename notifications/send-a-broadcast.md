---
description: "Write a broadcast notification for everyone in the tenant, chosen users or chosen roles, preview it, send it, and retract it later."
tags: [Platform, Notifications, Broadcasts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Send a broadcast

A broadcast is a notification you write yourself and send to everyone in the tenant, to chosen users, or to the holders of chosen roles. It arrives in the bell and the inbox as an announcement, and by email to readers whose preferences allow it. A broadcast is sent at once and cannot be edited afterwards.

## Before you begin

- The tenant selected in the scope menu. See [Realms and scopes](../concepts/realms-and-scopes.md).

## See sent broadcasts

<figure><picture><source srcset="../.gitbook/assets/platform-ops-broadcasts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-broadcasts.webp" alt="The Broadcasts list with three sent broadcasts, their audience, recipients, sending time, sender, expiry and state"></picture><figcaption><p>Sent broadcasts</p></figcaption></figure>

Open **Notifications**, then **Broadcasts**. Each row shows the **Broadcast** with its summary, when it was **Sent**, who sent it, and when it **Expires**.

1. **Audience**: everyone in the tenant, chosen users, or chosen roles.
2. **Recipients**: how many people received it.
3. **State**: **Active** while it is in its readers' feeds, then **Expired** or **Retracted**.
4. **Retract**: removes an active broadcast from every reader's feed. See [Retract a broadcast](#retract-a-broadcast).

## Write the broadcast

<figure><picture><source srcset="../.gitbook/assets/platform-ops-broadcast-composer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-broadcast-composer.webp" alt="The broadcast composer with the tone, severity, headline and summary of a maintenance notice, and the live preview beside it"></picture><figcaption><p>Compose a broadcast</p></figcaption></figure>

Select **New broadcast**.

1. **Tone**: the look of the notification.
2. **Severity**: how urgent it is. Readers are emailed only when it reaches their minimum severity.
3. **Headline**: what the reader sees first, up to 140 characters. An optional **Eyebrow** above it names the subject in two parts, for example "Platform | Maintenance".
4. **Summary**: one plain sentence, up to 280 characters. It is the preview in the bell and in the email.
5. **Live preview**: shows the notification exactly as readers will see it, as you type.

Lower in the composer:

| Section | What you add |
| --- | --- |
| **Body** | Blocks in order: heading, text, callout, facts, stats, chart, image, table, timeline, quote or divider. Move them up or down; the preview follows. |
| **Buttons** | Up to six. Each opens a Console page or an external link, or records the reader's answer: acknowledge, dismiss or snooze. |
| **Audience and expiry** | **Everyone**, **Specific users** or **Roles**, and when the broadcast leaves the feeds: in 1, 7 or 30 days. |

## Send it

1. Select **Review and send**. If something is missing, the composer lists the problems to fix at the top.
2. Read **Send this broadcast?** and confirm.

The broadcast appears in **Broadcasts** as **Active**.

| Limit | Value |
| --- | --- |
| Specific users | Up to 500 |
| Roles | Up to 20, reaching at most 1000 people |
| Expiry | At least 5 minutes and at most 365 days ahead |
| Images | PNG, JPEG or WebP, up to 2 MB and 4096 pixels per side |
| Buttons for everyone | Acknowledge, dismiss and snooze are only for chosen users or roles |

## Retract a broadcast

Select **Retract** on an active broadcast and confirm with **Retract broadcast**. It leaves the feed of its audience. Emails already delivered stay with their readers.

{% hint style="warning" %}
Retracting cannot be undone, and it does not recall emails already delivered.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Broadcasts** and send a broadcast | `notifications:broadcast` |
| Add a hero or block image | `notifications:compose` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You cannot send broadcasts** | You lack the permission to send broadcasts. | Ask an administrator. |
| An image is refused | It is larger than 2 MB or 4096 pixels, or not PNG, JPEG or WebP. | Use a smaller PNG, JPEG or WebP image. |
| A role audience is refused | A chosen role has no people that can be reached. | Choose another role, or specific users. |
| **Retract** cannot be selected | The broadcast already expired or was retracted. | Nothing to do. |

## Next steps

- [Read and manage notifications](notification-center.md)
- [Rich notification content](../reference/rich-notifications.md)
- [Set your notification preferences](notification-preferences.md)
