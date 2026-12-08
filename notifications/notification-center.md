---
description: "Read every product's notifications in one inbox: use the bell, open a notification in the reading pane, act on it, and mark or dismiss notifications."
tags: [Platform, Notifications]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Read and manage notifications

Every product sends its notifications to one inbox. The bell in the top bar shows the newest ones, and the notification inbox shows them all, with a reading pane and each notification's buttons.

| You want to | Read |
| --- | --- |
| Glance at what is new | [Use the bell](#use-the-bell) |
| Read, search and filter every notification | [Use the inbox](#use-the-inbox) |
| Answer a notification | [Act on a notification](#act-on-a-notification) |
| Tidy the inbox | [Mark and dismiss](#mark-and-dismiss) |

## Use the bell

The bell shows how many notifications are unread. Select it to see the newest ones:

- Switch between **All** and **Unread**.
- Select **Mark as read** on one, or **Mark all read** for all of them.
- Select one to open it in the inbox, or open the inbox or **Notification settings**.

A new notification also appears for a moment at the edge of the screen. A notification meant for everyone can appear as a banner under the top bar until you read it.

## Use the inbox

<figure><picture><source srcset="../.gitbook/assets/platform-ops-notification-center-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-notification-center.webp" alt="The notification inbox with its views, search and filters, the list of notifications, and the selected notification open in the reading pane"></picture><figcaption><p>The notification inbox</p></figcaption></figure>

Open the bell and select the inbox, or open **Notifications** in the navigation.

1. **All**: the first of the views. **Unread**, **Action needed** for notifications that wait for an answer, and **Read** follow. Under them, **Search notifications** finds a notification by its words, and the **Product**, **Category** and **Severity** filters narrow the list.
2. **Control Plane maintenance on Saturday**: a notification. Select one to open it in the reading pane beside the list, with its headline, its content and its buttons. Opening an unread notification marks it read. See [Rich notification content](../reference/rich-notifications.md).
3. **Acknowledge**: one of the notification's buttons. See [Act on a notification](#act-on-a-notification).

**Notification settings**, the gear at the top right, opens your notification preferences. See [Set your notification preferences](notification-preferences.md).

## Act on a notification

A notification can carry up to six buttons. A button can open a Console page or an allowed external link, run an action on the platform, acknowledge, dismiss, or snooze the notification. A snoozed notification leaves your feed and comes back unread at the time you chose. A button marked as dangerous asks you to confirm first, because what it runs cannot be undone from the Console.

## Mark and dismiss

- **Mark read** and **Mark unread** change the open notification.
- Tick notifications, or tick them all with the box at the top of the list, then choose **Mark read**, **Mark unread** or **Dismiss** for all of them at once.
- **Dismiss** removes a notification from your feed for good. There is no undo.

**Keyboard shortcuts**, at the top of the inbox, lists the keys: J and K move to the next and previous notification, Enter opens it, U marks it read or unread, X ticks it, Esc goes back to the list, and / moves to the search.

## Who can do what

| You want to | Permission |
| --- | --- |
| See notifications | `notifications:read` |
| Mark notifications read or unread, and dismiss them | `notifications:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A button does nothing the second time | The first press is still running. | Wait until it finishes. |
| **Acknowledge**, **Dismiss** or **Snooze** is refused | The notification was sent to the whole tenant, so one person cannot answer it for everyone. | Act on what it describes instead. |
| An external link is refused | The link points to a site that is not allowed. | Ask the sender for a link to an allowed site. |
| "No notification matches these filters." | The filters or the search hide every notification. | Clear the search, or show every value of each filter. |

## Next steps

- [Set your notification preferences](notification-preferences.md)
- [Send a broadcast](send-a-broadcast.md)
- [Rich notification content](../reference/rich-notifications.md)
