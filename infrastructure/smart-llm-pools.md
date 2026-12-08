---
description: "Connect model hosts, add and evaluate model endpoints, build Smart Pools, and assign a pool to Vela and Polaris in a tenant."
tags: [Platform, Infrastructure, AI, Vela, Polaris]
publishedAt: "2026-11-20"
updatedAt: "2026-12-06"
---

# Smart LLM Pools

**Infrastructure**, **Smart LLM Pools** connects the model hosts of a tenant and routes Vela and Polaris, the only two features that use a model, to the models that serve them. It runs on the Control Plane, not on Nodes.

| You want to | Read |
| --- | --- |
| See the hosts, endpoints, pools and assignments | [Find your way around](#find-your-way-around) |
| Add a model a host offers | [Add a model endpoint](#add-a-model-endpoint) |
| Route Vela or Polaris to a pool | [Build and assign a pool](#build-and-assign-a-pool) |
| Pick a model that is known to work | [Check the preferred models](#check-the-preferred-models) |

## Before you begin

- A model host the Control Plane can reach, and its credentials stored as a secret. See [Store and rotate secrets](../administration/manage-secrets.md).

## Find your way around

<figure><picture><source srcset="../.gitbook/assets/platform-ops-llm-pools-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-llm-pools.webp" alt="The Smart Pools tab of Smart LLM Pools with the Provider Hosts, Model Endpoints and Assignments tabs and the Preferred models button"></picture><figcaption><p>Smart LLM Pools</p></figcaption></figure>

1. **Provider Hosts**, **Model Endpoints**, **Smart Pools** and **Assignments**: the four tabs of the page, described in the table below.
2. **Preferred models**: the models Vela and Polaris are known to work with. See [Check the preferred models](#check-the-preferred-models).

| Tab | What it holds |
| --- | --- |
| **Provider Hosts** | The cloud or self-hosted model hosts the tenant connects to, with their health. **Add Provider Host** adds one. A host offers a connection test and the discovery of its models. |
| **Model Endpoints** | The models added from the hosts. Each one is evaluated before it can join a pool. **Add model endpoint** adds one. |
| **Smart Pools** | Routing policies built from evaluated endpoints, each with a role, a priority and a weight. A pool is validated and published before it can be used, and its route can be simulated. |
| **Assignments** | Which published pool and role each feature uses. **Save assignment** saves it. |

## Add a model endpoint

1. On **Model Endpoints**, select **Add model endpoint**.
2. Choose the **Provider host**.
3. Under **Provider model**, choose one of the models the host offers right now. A model the tenant already has on that host is marked **Already added**. You can also type the exact model or deployment ID, for example a model the host has not downloaded yet.
4. Add a **Display name (optional)**, the context window and the costs if you know them, and whether it supports tool calling and structured output.
5. Select **Add endpoint**, then **Evaluate capabilities** to check the model against what a pool needs.

## Build and assign a pool

Create a Smart Pool from evaluated endpoints, validate it and publish it. Then, on **Assignments**, choose the published pool and role for Vela or Polaris and select **Save assignment**. Until a tenant assigns a published pool to a feature, that feature's questions are refused. The Vela space walks through a first pool. See [Assign a model pool to Vela](/docs/vela/administration/assign-a-model-pool.md).

| Feature | What it does with the pool |
| --- | --- |
| Vela | The platform assistant. It answers questions and stages changes across every product, each change approved by you. |
| Polaris | Investigates alerts and reaches a verdict, within the Polaris execution policies. |

## Check the preferred models

<figure><picture><source srcset="../.gitbook/assets/platform-ops-preferred-models-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-preferred-models.webp" alt="The Preferred models sheet with a tab for Vela and one for Polaris, and each preferred model with its provider, fit, where it runs, context window, whether the realm has it and why"></picture><figcaption><p>Preferred models</p></figcaption></figure>

Select **Preferred models**.

1. **Vela** and **Polaris**: one tab for each feature, with the models it is known to work with.
2. **Fit**: keeps the models of one fit: **Recommended**, **Supported** or **Minimum**.

Each model shows its **Provider**, its **Fit**, what it **Runs on**, its **Context** window, whether it is **In this realm** (**Added** when the tenant already has an endpoint for the model) and **Why** it is preferred.

See [Preferred models](../reference/preferred-models.md) for what any model must do to serve each feature.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Smart LLM Pools** | `llm:read` |
| Add hosts, endpoints and pools, or change assignments | `llm:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A host shows **Unreachable** | The Control Plane cannot reach the host, or its credentials are refused. | Check the host's address and secret, then test the connection again. |
| "No model matches. Type its exact ID to add it." | The host does not list that model. | Type the exact model ID. |
| "Model does not meet the selected requirements. Review the result below." | The model lacks a capability the pool needs. | Choose another model, or lower the requirement. |
| "Assign an enabled pool with a published version." | The pool is not published, or it is disabled. | Publish the pool, then assign it. |

## Next steps

- [Preferred models](../reference/preferred-models.md)
- [Ask Vela from the Console](../vela/ask-vela.md)
- [Model pools and admission](/docs/vela/concepts/model-pools-and-admission.md)
