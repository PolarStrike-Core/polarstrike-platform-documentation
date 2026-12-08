---
description: "Look up the models Vela and Polaris are known to work with, what any model must do to serve them, and the limits that rule some models out."
tags: [Platform, Reference, Smart LLM Pools, AI, Vela, Polaris]
publishedAt: "2026-12-04"
updatedAt: "2026-12-05"
---

# Preferred models

Only two features in PolarStrike send prompts to a model: **Vela**, the platform assistant, and **Polaris**, which investigates alerts. Each runs on the Smart LLM Pool a tenant assigns to it. This page lists the models each one is known to work with, and what any other model must do to serve it.

The same lists open from **Preferred models** at the top right of **Infrastructure**, **Smart LLM Pools**. There, the **In this realm** column also shows **Added** when the tenant already has a model endpoint for the model. See [Check the preferred models](../infrastructure/smart-llm-pools.md#check-the-preferred-models).

## How to read the lists

| Column | Meaning |
| --- | --- |
| **Model** | The provider model ID, exactly as you enter or pick it under **Provider model** when you add a model endpoint |
| **Provider** | The provider integration the host uses |
| **Fit** | **Recommended**: the first choice at its size or price. **Supported**: works well. **Minimum**: the smallest or cheapest model that still works, with weaker results |
| **Runs on** | For a self-hosted model, the GPU memory one host needs to run it at the default quantization. For a cloud model, the provider runs it |
| **Context** | The context window in tokens |

A model that is not on a list can still serve Vela or Polaris if it meets every requirement in that list's section. Evaluate it before you put it in a pool.

## Vela

Vela answers questions and makes changes across every product. It finds the operation that matches a request, reads the fields it needs, and stages the change for your approval.

What the model must do:

- Answers every turn with one JSON object and nothing else, so Vela can run the tool it names.
- Keeps to a plan across several turns: finds the operation, reads the fields it needs, then stages the change for your approval.
- Context window of at least 32K tokens. On Ollama, set the context length to 32768 or more; its default is smaller and cuts the conversation short. See [Set the context length on Ollama](#set-the-context-length-on-ollama).
- Finishes each turn within 4,096 tokens, thinking included. Models that think at length before answering can run out.

| Model | Provider | Fit | Runs on | Context | Why |
| --- | --- | --- | --- | --- | --- |
| `gpt-oss:20b` | Ollama | Recommended | 16 GB of GPU memory | 128K | Trained for tool use and structured replies. Fast on one 16 GB GPU. |
| `qwen3:14b` | Ollama | Recommended | 12 GB of GPU memory | 40K | Reliable JSON and multi-step plans on one 12 GB GPU. |
| `qwen3:30b` | Ollama | Recommended | 24 GB of GPU memory | 40K | Mixture of experts: large-model answers at small-model speed on one 24 GB GPU. |
| `qwen3:32b` | Ollama | Recommended | 24 GB of GPU memory | 40K | The strongest dense model that fits one 24 GB GPU. |
| `gpt-oss:120b` | Ollama | Recommended | 80 GB of GPU memory | 128K | The best local choice for long multi-step changes. Needs an 80 GB GPU. |
| `qwen3:235b` | Ollama | Supported | 160 GB of GPU memory | 40K | Top local quality for hosts with several GPUs. |
| `llama3.3:70b` | Ollama | Supported | 48 GB of GPU memory | 128K | Strong general model that keeps the reply format. |
| `llama3.1:70b` | Ollama | Supported | 48 GB of GPU memory | 128K | Same footprint as llama3.3:70b and a little weaker. Prefer 3.3. |
| `mistral-small3.2:24b` | Ollama | Supported | 24 GB of GPU memory | 128K | Good at function-style replies, with a long context on one 24 GB GPU. |
| `gemma3:27b` | Ollama | Supported | 24 GB of GPU memory | 128K | Follows JSON instructions well. Vela does not need native tool calling, which it lacks. |
| `qwen2.5:32b` | Ollama | Supported | 24 GB of GPU memory | 32K | Dependable JSON. Its context is exactly the 32K minimum. |
| `qwen3:8b` | Ollama | Supported | 8 GB of GPU memory | 40K | Handles questions and single changes. Long multi-step requests need a larger model. |
| `qwen2.5:14b` | Ollama | Minimum | 12 GB of GPU memory | 32K | Keeps the reply format. Expect retries on multi-step changes. |
| `gemma3:12b` | Ollama | Minimum | 12 GB of GPU memory | 128K | Small and long-context. Expect retries on multi-step changes. |
| `llama3.1:8b` | Ollama | Minimum | 8 GB of GPU memory | 128K | The smallest model that keeps the reply format. Best for questions, not changes. |
| `claude-sonnet-4-6` | Anthropic | Recommended | The provider's cloud | 1M | Fast and precise with the reply format. It does not think unless asked, so every turn fits the limit. |
| `claude-opus-4-6` | Anthropic | Supported | The provider's cloud | 1M | The strongest of the 4.6 family, at a higher price. |
| `claude-sonnet-5-5` | Anthropic | Supported | The provider's cloud | 1M | The newest Sonnet. It thinks before each answer, and the thinking counts against the 4,096-token turn limit. |
| `claude-opus-5-5` | Anthropic | Supported | The provider's cloud | 1M | The newest Opus. It thinks before each answer, and the thinking counts against the 4,096-token turn limit. |
| `claude-fable-5-2` | Anthropic | Supported | The provider's cloud | 1M | The most capable Claude, at the highest price. It always thinks before answering. |
| `claude-haiku-5-5` | Anthropic | Supported | The provider's cloud | 1M | The lowest-cost current Claude. It thinks before each answer, which counts against the turn limit. |
| `claude-haiku-4-5` | Anthropic | Minimum | The provider's cloud | 200K | Low cost and fast. Less reliable on long multi-step changes. |
| `gpt-4.1` | OpenAI | Supported | The provider's cloud | 1M | Follows the reply format well over a long context. |
| `gpt-4.1-mini` | OpenAI | Minimum | The provider's cloud | 1M | Low cost. Less reliable on long multi-step changes. |

## Polaris

Polaris investigates an alert step by step and reaches a verdict. It keeps its own execution policies while it runs on the pool.

What the model must do:

- Returns strict JSON with the verdict, how confident it is, the severity, a summary and the recommended actions.
- Accepts a sampling temperature. Polaris sends 0.1 by default so the same evidence gives the same verdict. Models that refuse a temperature, such as Claude 4.7 and later and OpenAI reasoning models, cannot run investigations.
- Context window of at least 32K tokens: every step carries the alert, the evidence gathered so far and the plan. On Ollama, set the context length to 32768 or more.

| Model | Provider | Fit | Runs on | Context | Why |
| --- | --- | --- | --- | --- | --- |
| `qwen3:8b` | Ollama | Recommended | 8 GB of GPU memory | 40K | The default. Proven on investigations, with strict JSON on one 8 GB GPU. |
| `qwen3:14b` | Ollama | Recommended | 12 GB of GPU memory | 40K | Sharper verdicts than qwen3:8b on one 12 GB GPU. |
| `qwen3:32b` | Ollama | Recommended | 24 GB of GPU memory | 40K | The best verdict quality that fits one 24 GB GPU. |
| `qwen3:30b` | Ollama | Supported | 24 GB of GPU memory | 40K | Mixture of experts: fast steps on one 24 GB GPU. |
| `gpt-oss:20b` | Ollama | Supported | 16 GB of GPU memory | 128K | Structured output and a long evidence context on one 16 GB GPU. |
| `gpt-oss:120b` | Ollama | Supported | 80 GB of GPU memory | 128K | The highest local quality. Needs an 80 GB GPU. |
| `llama3.3:70b` | Ollama | Supported | 48 GB of GPU memory | 128K | Weighs conflicting evidence well and keeps the schema. |
| `mistral-small3.2:24b` | Ollama | Supported | 24 GB of GPU memory | 128K | Keeps the schema over a long context on one 24 GB GPU. |
| `gemma3:27b` | Ollama | Supported | 24 GB of GPU memory | 128K | Follows the JSON schema well on one 24 GB GPU. |
| `qwen2.5:14b` | Ollama | Minimum | 12 GB of GPU memory | 32K | Keeps the schema. Its context is exactly the 32K minimum. |
| `llama3.1:8b` | Ollama | Minimum | 8 GB of GPU memory | 128K | Keeps the schema, but is weaker at weighing conflicting evidence. |
| `qwen3:4b` | Ollama | Minimum | 4 GB of GPU memory | 40K | For small hosts. Expect more inconclusive verdicts. |
| `claude-sonnet-4-6` | Anthropic | Recommended | The provider's cloud | 1M | Precise verdicts at a fixed temperature. The best cloud choice for Polaris. |
| `claude-opus-4-6` | Anthropic | Supported | The provider's cloud | 1M | The strongest model that still accepts a temperature, at a higher price. |
| `claude-haiku-4-5` | Anthropic | Supported | The provider's cloud | 200K | Low cost for high alert volumes. |
| `gpt-4.1` | OpenAI | Supported | The provider's cloud | 1M | Keeps the schema over a long evidence context. |
| `gpt-4.1-mini` | OpenAI | Minimum | The provider's cloud | 1M | Low cost. Weaker at weighing conflicting evidence. |

## Models that do not work yet

- **OpenAI reasoning models**, such as the GPT-5 family and the o series, refuse the answer length limit as the OpenAI connector sends it, and refuse a sampling temperature. Neither Vela nor Polaris can use them yet.
- **Claude 4.7 and later** refuse a sampling temperature, so Polaris cannot use them. Vela sends no temperature and can.

## Set the context length on Ollama

Ollama loads a model with a context length smaller than both lists need. Set it to at least 32768 tokens on the Ollama host before you evaluate a model. On Windows, set Ollama's context length variable:

```powershell
setx OLLAMA_CONTEXT_LENGTH 32768
```

Restart Ollama afterwards. On Linux, set the same variable in the Ollama service's environment instead. Ollama's own documentation describes it.

## Add a preferred model

1. On **Provider Hosts**, select **Add Provider Host** to add the host that serves the model, then select **Test connection**.
2. On **Model Endpoints**, select **Add model endpoint** and choose the host. Pick the model under **Provider model** from the models the host offers, or type its exact ID.
3. Select **Evaluate capabilities**, add the endpoint to a Smart Pool, publish the pool, and assign it to Vela or Polaris on **Assignments**. See [Smart LLM Pools](../infrastructure/smart-llm-pools.md).

## Next steps

- [Smart LLM Pools](../infrastructure/smart-llm-pools.md)
- [Assign a model pool to Vela](/docs/vela/administration/assign-a-model-pool.md)
- [Permissions](permissions.md)
