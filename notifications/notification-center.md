---
description: "Read notifications from every product in the bell and the notification center, act on them, and mark, select or dismiss them."
tags: [Platform, Notifications]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Read and manage notifications

Every product sends its notifications to one inbox. The bell in the top bar shows the newest ones. The notification center at `/console/notifications` shows them all, with a reading pane and the notification's actions.

## Before you begin

- `notifications:read` to list notifications, and `notifications:manage` to mark them read or unread and to dismiss them. See [Permissions](../reference/permissions.md).

## Use the bell

The bell shows the number of unread notifications, up to **99+**. Select it to open **Notifications**:

- Switch between **All** and **Unread**.
- Select **Mark as read** on an entry, or **Mark all read** for every entry.
- Select an entry to open it in the notification center.
- Select **Open notification center**, or the gear **Notification settings**.

The feed refreshes every 20 seconds. A new unread notification also appears as a toast: an error toast for `critical` severity, a warning toast for `warning`, an info toast otherwise. A notification meant for the banner appears under the top bar instead, until you mark it read.

## Use the notification center

1. Open the bell and select **Open notification center**, or open **Notifications** in the navigation.
2. Choose a view: **All**, **Unread**, **Action needed** or **Read**. **Action needed** holds notifications with pending actions.
3. Search with **Search notifications**, and filter by **Product**, **Category** or **Severity**.
4. Select a notification. It opens in the reading pane and is marked read.

The reading pane shows the full notification: its headline, its content blocks and its buttons. See [Rich notification content](../reference/rich-notifications.md).

<figure><picture><source srcset="../.gitbook/assets/platform-notification-center-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-notification-center.png" alt="The notification center with the All, Unread, Action needed and Read views, the notification list and the reading pane"></picture><figcaption><p>The notification center with a notification open in the reading pane.</p></figcaption></figure>

## Act on a notification

A notification can carry up to six buttons. A button can open a Console page or an allowed external link, run a Control Plane command, acknowledge, dismiss, or snooze the notification. A snoozed notification leaves your feed and returns unread at the chosen time. A danger button that has no confirmation of its own asks "{label}?" first, because it runs on the Control Plane and cannot be undone from the Console.

## Mark, select and dismiss

- **Mark read** and **Mark unread** change the state of the open notification.
- Tick rows, or select every row with the header checkbox, then use **Mark read**, **Mark unread** or **Dismiss** from the bulk toolbar.
- **Dismiss** removes a notification from your feed for good. There is no undo.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `J` or Down | Next notification |
| `K` or Up | Previous notification |
| `Enter` | Read the selected notification |
| `U` | Mark read or unread |
| `X` | Select for a bulk action |
| `Esc` | Back to the list |
| `/` | Search notifications |

## Errors

| Code | Meaning |
| --- | --- |
| `NOTIFICATION_ACTION_IN_PROGRESS` | Another press of the same button is running. |
| `NOTIFICATION_ACTION_NOT_FOUND` | The action does not exist, or the notification is not visible to you. |
| `NOTIFICATION_ACTION_SHARED_AUDIENCE` | Acknowledge, dismiss and snooze are not available on a notification sent to the whole tenant. |
| `NOTIFICATION_LINK_HOST_NOT_ALLOWED` | The external link points to a host that is not allowed. |

## Next steps

- [Set your notification preferences](notification-preferences.md)
- [Send a broadcast](send-a-broadcast.md)
- [Rich notification content](../reference/rich-notifications.md)
