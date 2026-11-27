---
description: "Look up what a rich notification can contain: its hero, content blocks, entity chips, images and action buttons, with their limits."
tags: [Platform, Reference, Notifications]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Rich notification content

A rich notification is a short article. The bell shows its summary. The notification center shows all of it: a hero, content blocks and action buttons. Products and broadcasts use the same format.

## Parts

| Part | Content | Limit |
| --- | --- | --- |
| Summary | One plain sentence: the preview in the bell and the email preheader | 1 to 280 characters |
| Hero tone | `neutral`, `info`, `success`, `warning` or `danger` | |
| Eyebrow | Two parts separated by " \| ", for example `Platform \| Maintenance`. Defaults to the product and category. | Up to 60 characters |
| Headline | The title | 1 to 140 characters |
| Hero image and key figure | An optional image and an optional stat beside the headline | |
| Blocks | The body | Up to 40 |
| Buttons | Actions | Up to 6 |

## Blocks

| Block | Shows |
| --- | --- |
| heading, paragraph, callout, quote, divider | Text structure. Paragraphs accept Markdown. |
| facts, stats, table | Labelled values, figures and tabular data |
| chart | A line, bar, area, donut, sparkline, gauge or heatmap chart |
| image | An uploaded image with alt text |
| code | Code in StrikeQL, JSON, Text, YAML, SQL, PowerShell or Bash, with **Copy** |
| timeline, progress | Ordered events and progress |
| entities | Chips for Host, User, IP address, Domain, Hash, Detection Rule, Case, Incident, Alert, Index, Node, Indexer, Source, Pack, Report, File and Item |

The broadcast composer offers every block except code, entities and progress.

An image is an uploaded asset with required alt text, never a URL. Images load through the authorized asset endpoint. A notification has no file attachments.

## Buttons

| Kind | Effect |
| --- | --- |
| navigate | Opens a Console page |
| external | Opens an `https` link to an allowed host |
| command | Runs a Control Plane command, with an optional confirmation and text input |
| acknowledge, dismiss | Records the acknowledgement, or removes the notification from your feed |
| snooze | Hides the notification for one of 1 to 4 offered lengths, each 5 to 10080 minutes |

A button can be styled primary, secondary, danger or link. A disabled button explains why, for example "This notification expired {date}." or "Done by {name} {time}".

## Footer facts

The reading pane ends with the notification's **Category**, **Source**, **Received**, **Read**, **Snoozed until** and **Expires**.

## Related

- [Read and manage notifications](../notifications/notification-center.md)
- [Send a broadcast](../notifications/send-a-broadcast.md)
- [Set your notification preferences](../notifications/notification-preferences.md)
