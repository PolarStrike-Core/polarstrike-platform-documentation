---
description: "Look up what a rich notification can contain: its hero, content blocks, entity chips, images and action buttons, with their limits."
tags: [Platform, Reference, Notifications]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Rich notification content

A rich notification is a short article. The bell shows its summary, and the notification center shows all of it: a hero, content blocks and buttons. Products and broadcasts use the same format.

## Parts

| Part | Content | Limit |
| --- | --- | --- |
| **Summary** | One plain sentence: the preview in the bell and in the email | 1 to 280 characters |
| **Tone** | **Neutral**, **Information**, **Success**, **Warning** or **Danger** | |
| **Eyebrow** | Two parts with " \| " between them, for example "Platform \| Maintenance". Without one, the product and category show. | Up to 60 characters |
| **Headline** | The title | 1 to 140 characters |
| Hero image and key figure | An optional image and an optional figure beside the headline | |
| Blocks | The body | Up to 40 |
| Buttons | Actions for the reader | Up to 6 |

## Blocks

| Block | Shows | Limit |
| --- | --- | --- |
| **Heading**, **Text**, **Callout**, **Quote**, **Divider** | The structure of the text. Text accepts Markdown. | Up to 4000 characters of text |
| **Facts** | Labelled values | Up to 24 |
| **Stats** | Key figures with their units | Up to 6 |
| **Chart** | A **Bar**, **Line**, **Area**, **Donut**, **Sparkline**, **Gauge** or **Heatmap** chart | Up to 6 series of 200 points |
| **Table** | Rows and columns | Up to 8 columns and 50 rows |
| **Timeline** | Events in order | Up to 20 |
| **Image** | An uploaded image with its alt text | |
| Code | Code in StrikeQL, JSON, Text, YAML, SQL, PowerShell or Bash, with **Copy** | |
| Progress | How far a task has come | |
| Entities | Chips for a Host, User, IP address, Domain, Hash, Detection Rule, Case, Incident, Alert, Index, Node, Indexer, Source, Pack, Report, File or Item | |

The broadcast composer offers every block except code, progress and entities. Products add those.

An image is always uploaded with its alt text, up to 200 characters. A notification never loads an image from a link, and it has no file attachments.

## Buttons

| What it does | Effect |
| --- | --- |
| **Open a console page** | Opens a page of the Console |
| **Open an external link** | Opens a secure link to an allowed site |
| **Acknowledge** | Records that the reader saw it |
| **Dismiss** | Removes the notification from the reader's feed |
| **Snooze** | Hides the notification for one of up to four lengths, each from 5 minutes to 7 days |
| Run an action | Runs an action on the Control Plane, with an optional confirmation and text input. Only products add it. |

Each button has a **Style**: **Primary**, **Secondary**, **Danger** or **Link**, and a label of up to 40 characters. A button that can no longer be used explains why, for example that the notification expired or who already acted on it.

## Footer facts

The reading pane ends with the notification's **Category**, **Source**, **Received**, **Read**, **Snoozed until** and **Expires**.

## Next steps

- [Read and manage notifications](../notifications/notification-center.md)
- [Send a broadcast](../notifications/send-a-broadcast.md)
- [Set your notification preferences](../notifications/notification-preferences.md)
