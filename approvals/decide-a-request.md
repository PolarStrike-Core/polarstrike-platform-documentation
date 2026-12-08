---
description: "Find the requests that wait for your decision in Approvals, read what approving runs, approve or reject them, and withdraw a request of your own."
tags: [Platform, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Approve or reject a request

Some actions wait for a person to decide before they run, such as deleting an Index or a change staged by Vela. **Approvals** lists every such request you can see, from every product. Open it from the **Account** group of the navigation.

A request waits under **Needs my decision** for the people who may decide it. When it has all the approvals it needs, the action runs, and the result stays on the request.

| You want to | Read |
| --- | --- |
| See what waits for you | [Find a request](#find-a-request) |
| Read a request and decide | [Decide](#decide) |
| Take back a request you raised | [Withdraw your own request](#withdraw-your-own-request) |
| Know who may decide a kind of request | [Request kinds](#request-kinds) |

## Find a request

<figure><picture><source srcset="../.gitbook/assets/platform-ops-approvals-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-approvals.webp" alt="The Approvals inbox on Needs my decision with three pending requests, their subject, state, approvals, who raised them, when, and when they expire"></picture><figcaption><p>Approvals</p></figcaption></figure>

Each row shows the **Request**, its **Subject**, **State**, who it was **Raised by**, when it was **Raised**, and when it **Expires** without a decision.

1. **Needs my decision**: the requests you may approve or reject now. **Pending**, **My requests**, **Closed** and **All** follow. **Search requests** finds a request by its words.
2. **Request kind**: keeps one kind of request.
3. **Approvals**: how many approvals the request has, out of how many it needs.
4. **Set the request timeout of this tenant to 60 seconds**: a request. Select a row to open it.

## Decide

<figure><picture><source srcset="../.gitbook/assets/platform-ops-approval-request-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-approval-request.webp" alt="An approval request open in its sheet with who raised it, who decides, what approving runs, and the Approve and More actions buttons"></picture><figcaption><p>An approval request</p></figcaption></figure>

The sheet shows who the request was **Raised by**, its **Decisions** so far, and its **Result**.

1. **Who decides**: anyone with the permission to decide, someone other than the requester, or only the person it was made for. See [Request kinds](#request-kinds).
2. **What approving runs**: the exact values the action receives. They cannot change after the request is raised.
3. **Approve**: approves the request. Confirm in the dialog. When yours is the last approval needed, the action runs at once, as you, with your permissions checked again.
4. **More actions**: holds **Reject**, **Withdraw** for your own request, and **Open where it was raised**.

To reject, select **Reject** under **More actions**, give the reason, and select **Reject request**. One rejection closes the request, its action never runs, and the requester sees your reason.

Some requests need details that only the page where they were raised collects. The sheet then shows **Approve where it was raised**: select **Open where it was raised** to approve it there. You can still reject it here.

If the approved action fails, the request stays pending and the sheet says why. Correct the cause and approve again, or select **Run the approved command again** on an approved request.

## Withdraw your own request

Open a request you raised, select **Withdraw** under **More actions**, then **Withdraw request**. Its action never runs.

## Request kinds

| Kind | Product | Who decides | Permission to decide |
| --- | --- | --- | --- |
| Change staged by Vela | Platform | Only the person it was made for | `vela:use` |
| Case change proposed by Vela | Atlas | Anyone with the permission to decide | `cases:update` |
| Index deletion | Atlas | Someone other than the requester | `indexes:delete:approve` |
| Realm cryptographic erase | Atlas | Someone other than the requester | `indexes:crypto_erase:approve` |
| Indicator publication proposed by automation | Forecast | Someone other than the requester | `forecast:publish` |
| Activate a Forecast event policy | Forecast | Someone other than the requester | `forecast:automation.approve` |

A request needs from one to five approvals, and waits at most 90 days. Index deletion and Realm cryptographic erase are decided from the Atlas Indexes page, and Activate a Forecast event policy from Forecast settings.

## Who can do what

Each kind of request names its own permissions: one to see it, and one to decide it. The decide permission of each kind is in [Request kinds](#request-kinds).

| You want to | Permission |
| --- | --- |
| See a Case change proposed by Vela | `cases:read` |
| See an Indicator publication or a Forecast event policy request | `forecast:read` |
| See an Index deletion | `indexes:delete:approve` |
| See a Realm cryptographic erase | `indexes:crypto_erase:approve` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "You cannot decide this request." | You raised it and its kind needs someone else, you lack its decide permission, or you already decided. | Ask another approver. |
| The request is no longer pending | Someone decided, withdrew or applied it, or it expired. | Read its **Result**. |
| "The request was not withdrawn" | Only the requester may withdraw, or it is no longer pending. | Ask the requester, or read its state. |
| "Give the reason for rejecting." | A rejection needs a reason. | Write what the requester is told. |

## Next steps

- [Read and manage notifications](../notifications/notification-center.md)
- [Ask Vela from the Console](../vela/ask-vela.md)
- [Cross-product features](../cross-product-features.md)
