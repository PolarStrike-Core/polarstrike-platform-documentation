---
description: "Find approval requests from every product, approve or reject them, withdraw your own, and follow what an approved command ran."
tags: [Platform, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Approve or reject a request

Some actions in the products wait for a human decision before their command runs. **Approvals** lists every such request you can see, from every product. Open it from the **Account** group of the navigation.

## Before you begin

- The decide permission of the request's kind. Each kind names its own view and decide permissions. See [Request kinds](#request-kinds).
- For a kind that separates duties, another person than the requester. See [Who decides](#who-decides).

## Find a request

Choose a view:

| View | Shows |
| --- | --- |
| **Needs my decision** | Requests you may approve or reject now |
| **Pending** | Every pending request you can see |
| **My requests** | Requests raised in your name |
| **Closed** | Applied, rejected, expired and withdrawn requests |
| **All** | Every request you can see |

Search with **Search requests**, or filter by **Request kind**. Each row shows the **Request**, **Subject**, **State**, **Approvals** ("{x} of {y}"), **Raised by**, **Raised** and **Expires**.

## Decide

1. Select the request. The detail sheet shows **Request**, **What approving runs** (the exact command arguments and their **Payload digest**), **Decisions** and **Result**.
2. Choose:
   - **Approve**, then confirm with **Approve**. If yours is the last approval needed, the command runs now, as you, with your permissions checked again.
   - **Reject**, enter the **Reason** (required, up to 2000 characters), and select **Reject request**. One rejection closes the request and the requester sees your reason.
3. If the request needs details only the raising product can collect, the sheet shows **Approve where it was raised**. Select **Open where it was raised** to approve it there. You can still reject it here.

The arguments cannot change after the request is raised.

## Withdraw your own request

Open your request and select **Withdraw**, then **Withdraw request**. Its command never runs.

## When the command refuses

If the approved command fails, the sheet shows **The command refused: {code}** and the request stays pending. Correct the cause, then approve again, or select **Run command again** on an approved request.

## Who decides

| Rule | Meaning |
| --- | --- |
| **Anyone with the decide permission** | The requester may approve their own request |
| **Someone other than the requester** | Four-eyes: the requester may not decide |
| **Only the person it was made for** | Suggestions made for one user, visible only to them |

A request needs one to five approvals. It expires after at most 90 days.

## Request kinds

| Kind | Product | Decide permission | Who decides |
| --- | --- | --- | --- |
| Incident change proposed by Vela | Atlas | `incidents:update` | Anyone with the decide permission |
| Index deletion | Atlas | `indexes:delete:approve` | Someone other than the requester |
| Realm cryptographic erase | Atlas | `indexes:crypto_erase:approve` | Someone other than the requester |
| Indicator publication proposed by automation | Forecast | `forecast:publish` | Someone other than the requester |
| Entity merge suggested by Forecast AI | Forecast | `forecast:intelligence.resolve` | Only the person it was made for |
| Search suggested by Forecast AI | Forecast | `forecast:read` | Only the person it was made for |
| Report draft suggested by Forecast AI | Forecast | `forecast:manage` | Only the person it was made for |

## Errors

| Code | Meaning |
| --- | --- |
| `APPROVAL_NOT_PENDING` | The request was already decided, withdrawn or applied. |
| `APPROVAL_EXPIRED` | The request expired before a decision. |
| `APPROVAL_CHANGED` | The request changed since you opened it. Reload it. |
| `APPROVAL_OWN_REQUEST` | The kind separates duties and you raised the request. |
| `APPROVAL_ALREADY_DECIDED` | You already decided this request. |
| `APPROVAL_NOT_REQUESTER` | Only the requester may withdraw. |
| `APPROVAL_PAYLOAD_INTEGRITY_FAILED` | The arguments no longer match their digest. |

## Next steps

- [Read and manage notifications](../notifications/notification-center.md)
- [Ask Vela from the Console](../vela/ask-vela.md)
- [Cross-product features](../cross-product-features.md)
