---
description: "Open Vela from any Console page, check what it needs to answer, and find the Vela documentation."
tags: [Platform, Vela, AI]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Ask Vela from the Console

Vela is the assistant built into the Console. It answers questions in your realm, runs the tools you are permitted to use, and stages changes for approval instead of making them. The Vela space documents it in full. This page covers how the platform exposes it.

## Before you begin

- `vela:use`. Without it, **Ask Vela** is missing from the navigation and its questions are refused. See [Give people access to Vela](/docs/vela/administration/give-access.md).
- A license that includes the platform feature `vela`. The built-in trial includes it. Otherwise questions fail with `FEATURE_NOT_LICENSED`. See [Licensing states](../concepts/licensing-states.md).
- A published Smart LLM Pool assigned to the Vela consumer in your realm. Otherwise questions fail with `LLM_POOL_NOT_ASSIGNED`. See [Assign a model pool to Vela](/docs/vela/administration/assign-a-model-pool.md).

## Open Vela

Vela opens in three places:

| Entry point | Opens |
| --- | --- |
| **Ask Vela** in the top bar | The full workspace at `/console/ask-vela` |
| **Ask Vela** in the **Account** group of the navigation | The same workspace |
| The floating launcher at the bottom right of every product page | A compact panel with the tabs **Chat**, **History** and **Evidence** |

In the workspace, type in **Ask Vela** and press `Enter`. `Shift+Enter` adds a new line. **Run history** lists every question you asked in the realm, with its tool calls, citations and token use.

## What Vela can do

Vela runs as you, in your realm. It offers a tool only when you hold the tool's permission. Atlas provides the tools: **Summarize an incident**, **Summarize Atlas health** and **Propose an incident change**. A proposed change is staged as the approval request **Incident change proposed by Vela** and changes nothing until someone approves it. See [Approve or reject a request](../approvals/decide-a-request.md).

{% hint style="info" %}
Conversations are saved in your browser for your account. Runs are recorded on the Control Plane and kept for the realm's retention period.
{% endhint %}

## Related

- [Vela documentation](/docs/vela)
- [Smart LLM Pools](../infrastructure/smart-llm-pools.md)
- [Troubleshoot Vela](/docs/vela/troubleshooting.md)
