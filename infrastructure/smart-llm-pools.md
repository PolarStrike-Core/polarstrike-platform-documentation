---
description: "Understand Smart LLM Pools: the realm registry of model providers and the routing pools that Vela, assistants and products use."
tags: [Platform, Infrastructure, Smart LLM Pools, AI]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Smart LLM Pools

**Infrastructure** > **Smart LLM Pools** manages the model providers and model routing of a realm for Vela, assistants and products. It runs on the Control Plane, not on Nodes. Its description reads "Manage providers and model routing for Vela, assistants, and products in this realm."

## Before you begin

- `llm:read` to open **Smart LLM Pools**, and `llm:manage` to add hosts, endpoints and pools or change assignments. See [Permissions](../reference/permissions.md).
- A model provider that the Control Plane can reach, and its credentials stored as a secret. See [Store and rotate secrets](../administration/manage-secrets.md).

## The four tabs

| Tab | Holds | Primary action |
| --- | --- | --- |
| **Provider Hosts** | The cloud or self-hosted providers the realm connects to | **Add Provider Host** |
| **Model Endpoints** | The models discovered on a host or added by provider ID, each evaluated before it joins a pool | **Add model endpoint** |
| **Smart Pools** | Governed routing policies built from evaluated endpoints, with roles, priority and weight | **New Smart Pool** |
| **Assignments** | Which published pool and role each consumer uses | **Save assignment** |

A host offers **Test connection**, **Discover models** and **Archive**. An endpoint offers **Edit endpoint**, **Evaluate**, **Enable** and **Disable**. A pool offers **Validate**, publish, **Archive** and **Simulate route**.

## Consumers

A consumer is a feature that sends prompts to a pool. The Vela consumer is described as **The platform conversation assistant.** Until a realm assigns a published pool to a consumer, its requests fail. For Vela the code is `LLM_POOL_NOT_ASSIGNED`.

## Build and assign a pool

The Vela documentation walks through building a first pool and assigning it: add a provider host, evaluate its models, create and publish a pool, and assign it on **Assignments**. See [Assign a model pool to Vela](/docs/vela/administration/assign-a-model-pool.md).

## Related

- [Ask Vela from the Console](../vela/ask-vela.md)
- [Model pools and admission](/docs/vela/concepts/model-pools-and-admission.md)
- [Permissions](../reference/permissions.md)
