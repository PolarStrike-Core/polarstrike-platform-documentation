---
description: "Open Vela from the Console, ask it a question, find earlier conversations, and know what Vela may do in your tenant."
tags: [Platform, Vela, AI]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Ask Vela from the Console

Vela is the assistant built into the Console. It answers questions in your tenant, uses only the tools you are allowed to use, and stages changes for your approval instead of making them. The Vela space documents it in full; this page covers how the Console offers it.

## Before you begin

- A License that includes Vela. The built-in trial includes it. See [Licensing states](../concepts/licensing-states.md).
- A published Smart LLM Pool assigned to Vela in your tenant. See [Assign a model pool to Vela](/docs/vela/administration/assign-a-model-pool.md).

## Ask a question

<figure><picture><source srcset="../.gitbook/assets/platform-ops-ask-vela-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-ask-vela.webp" alt="The Ask Vela workspace with the chat history, the search of conversations, the message box and the Send message button"></picture><figcaption><p>Ask Vela</p></figcaption></figure>

Select **Ask Vela** in the top bar.

1. **New chat**: starts a new conversation. Earlier ones are listed below it, with the active and the archived ones apart.
2. **Search**: finds an earlier conversation by its words.
3. **Ask Vela**: type your question. Enter sends it, and Shift+Enter adds a new line. You can add attachments too.
4. **Send message**: sends the question. While Vela answers, **Stop response** ends the answer.

Vela also opens from the launcher at the bottom right of every product page, as a compact panel. With the permission to read model pools, the workspace also links to the model assignment of Vela.

## What Vela can do

Vela acts as you, in your tenant. It offers a tool only when you hold that tool's permission. When it proposes a change, it stages the change as an approval request, such as **Change staged by Vela**, and nothing changes until you approve it. See [Approve or reject a request](../approvals/decide-a-request.md).

{% hint style="info" %}
Every question is recorded on the Control Plane, with the tools Vela used and its citations, and kept for the tenant's retention period. Administrators read them under **Vela Audit**. See [Review the audit trail](../administration/review-the-audit-trail.md#review-vela-runs).
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Ask Vela | `vela:use` |
| Read every question asked in the tenant | `vela:runs:read` |
| See the model assignment | `llm:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Ask Vela** is missing | You lack the permission to use Vela. | Ask an administrator. See [Give people access to Vela](/docs/vela/administration/give-access.md). |
| "Vela is not ready to take a message yet." | No published model pool is assigned to Vela in the tenant, or the License does not include it. | Assign a pool under **Smart LLM Pools**, **Assignments**. See [Smart LLM Pools](../infrastructure/smart-llm-pools.md). |
| "Vela is still answering another message." | The previous answer has not finished. | Wait, or select **Stop response**. |

## Next steps

- [Vela documentation](/docs/vela/README.md)
- [Smart LLM Pools](../infrastructure/smart-llm-pools.md)
- [Approve or reject a request](../approvals/decide-a-request.md)
