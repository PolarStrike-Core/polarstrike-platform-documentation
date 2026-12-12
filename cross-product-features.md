---
description: "See every feature that connects two or more PolarStrike products on one platform, what moves between them, and where each product documents its side."
tags: [Platform, Cross-product, Integration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Cross-product features

PolarStrike is one platform with several products. They share one Control Plane, one sign-in, one set of tenants and roles and one Node, and several of them hand work to each other. This page lists every connection that exists today, what moves, and where each product explains its side.

1. **Forecast publishes** an indicator, or sends Atlas a Detection Rule built from it.
2. **Atlas detects.** A Detection Rule matches Telemetry and opens an alert.
3. **Polaris investigates.** It pulls the Atlas alert and opens or joins an investigation.
4. **Status goes back.** When an analyst triages the alert in Polaris, Atlas receives the new status.
5. **Verdict to Forecast.** When the alert is closed with a disposition, Forecast learns whether its intelligence was right.

| You want to know about | Read |
| --- | --- |
| One host running roles of several products | [One Node for several products](#one-node-for-several-products) |
| Where each product keeps its data | [Indexers owned by a product](#indexers-owned-by-a-product) |
| Atlas alerts worked in Polaris | [Atlas alerts in Polaris](#atlas-alerts-in-polaris) |
| Threat intelligence reaching Atlas | [Forecast intelligence in Atlas](#forecast-intelligence-in-atlas) |
| Turning findings into Forecast indicators | [Promote into Forecast](#promote-into-forecast) |
| Blocking known threats on the AI gateway | [Indicators enforced on the gateway](#indicators-enforced-on-the-gateway) |
| Intelligence and searches during a Polaris investigation | [Forecast and Atlas in Polaris investigations](#forecast-and-atlas-in-polaris-investigations) |
| Frontier detections in Atlas | [Frontier detection content in Atlas](#frontier-detection-content-in-atlas) |
| What every product shares | [Shared platform services](#shared-platform-services) |

## One Node for several products

A Node runs the roles its Node Policy gives it, and the roles come from the products: `collector` (Atlas), `scanner` (Keystone), `gateway` and `engine` (Frontier), and `executor` (Polaris). One host can run the Atlas collector, the Keystone scanner and the three Frontier roles together. Frontier and Polaris cannot share a host.

In the Node Policy editor, each product that the policy includes adds its own tab with the settings of its roles. A role is offered only when its product is licensed.

- Platform: [Create and publish a Node Policy](infrastructure/publish-a-node-policy.md), [Node roles](reference/node-roles.md)
- Products: [Frontier](/docs/frontier/working-with-other-products.md), [Polaris](/docs/polaris/working-with-other-products.md), [Keystone](/docs/keystone/working-with-other-products.md), [Atlas](/docs/atlas/working-with-other-products.md)

## Indexers owned by a product

Only Atlas and Forecast own Indexers, and an Indexer belongs to its product for good. Atlas starts with the Indexes `internal`, `metrics` and `audit` for platform Telemetry, and each pack adds the Index its integration writes to. Forecast keeps its intelligence, source records, observations, activity and work queue in Indexes of its own.

Every Node writes its own logs and metrics to `internal` and `metrics`. A Frontier Node writes its requests, decisions and audit records, including AI indicators of compromise, to the Atlas Index its Node Policy names in **Default Index**; until one is named, they wait on the Node. Polaris and Keystone keep no Telemetry Indexes.

- Platform: [Enroll an Indexer](infrastructure/enroll-an-indexer.md), [Manage an Indexer](infrastructure/manage-an-indexer.md)

## Atlas alerts in Polaris

Polaris reads Atlas alerts through its built-in connector **PolarStrike Atlas**:

1. Create an API key with the permission preset **Polaris Atlas connector key**. See [Create an API key](identity/create-an-api-key.md).
2. In Polaris, open **SIEM Connectors**, select **Browse marketplace**, choose **PolarStrike Atlas** and select **Connect**.

Polaris then pulls new alerts in pages of 200 and opens or joins investigations. When an analyst triages an alert in Polaris, Polaris writes the status back to Atlas.

- Products: [Connect Atlas to Polaris](/docs/polaris/siem-connectors/connect-atlas.md), [Polaris](/docs/polaris/working-with-other-products.md)

## Forecast intelligence in Atlas

| What Forecast sends | Where it starts in Forecast | What appears in Atlas |
| --- | --- | --- |
| Live indicators | Published indicators, once Forecast is added as a source in Atlas **Threat Intelligence** | Alerts of **Indicator match** Detection Rules, which check every live indicator against your Telemetry |
| Hunt package | **Sharing**, package kind **Hunt package** | A planned hunt with its StrikeQL query |
| Detection proposal | **Sharing**, package kind **Detection proposal** | A draft Detection Rule, turned off until you review it |
| Watch an indicator | An indicator, **Watch in SIEM** | A Detection Rule, turned off until you review it |
| Watch Windows accounts | An indicator, **Watch in SIEM**, then **Configure live account SID rule** | An Atlas rule that matches exact Windows account identifiers in Security events |
| Alert matches | Automatic | **Threat intelligence** on the Atlas alert lists the Forecast indicators that match it |

Atlas can also ask Forecast a question about a value from an alert, a case, an incident or an event in Discover, under **Intelligence requests**. Forecast answers under **Sharing**, **Product requests**.

- Products: [Forecast and Atlas](/docs/forecast/other-products/atlas.md), [Atlas](/docs/atlas/working-with-other-products.md), [Hunt for threat intelligence indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md)

## Promote into Forecast

| From | Action | Result in Forecast |
| --- | --- | --- |
| An Atlas alert | **Promote to indicators** | One indicator per value you keep, staged for review or published |
| Frontier **Inspection**, **AI IoCs** | **Promote** | One indicator, tagged as coming from the AI firewall |
| An Atlas playbook | The step **Add indicator** | One indicator, recorded as made by that playbook |

When an analyst closes an Atlas alert that a Forecast rule opened, the disposition also reaches Forecast, and alerts from those rules count as sightings of the indicator.

- Products: [Investigate and close an alert](/docs/atlas/security/alerts.md), [Promote an AI IoC to Forecast](/docs/frontier/inspection/promote-an-ai-ioc.md), [Forecast and other products](/docs/forecast/other-products/README.md)

## Indicators enforced on the gateway

In Forecast **Settings**, **Integrations**, **Node push-back** sends up to 5,000 indicators to Nodes with their policy. The Frontier `gateway` role checks traffic against them as it passes. On a match, the Node reports a threat match to Atlas, where playbooks that start **On threat match** run, and Forecast records a sighting.

- Products: [Forecast, Frontier and Polaris](/docs/forecast/other-products/frontier-and-polaris.md), [Frontier](/docs/frontier/working-with-other-products.md)

## Forecast and Atlas in Polaris investigations

Polaris investigations compare every alert with the published Forecast indicators, find the reports and actors behind a value, and may ask Forecast for an assessment. There is nothing to connect. The sources Polaris adds on its own **Intelligence** page are used beside Forecast, and a case that ends as a true positive is reported back as a sighting.

Polaris also counts, compares and searches Atlas Telemetry with StrikeQL, and each record of an investigation shows the query it ran. An analyst can hand an Atlas case over to Polaris, and a recommended action that a second person approves can start Atlas playbooks.

- Products: [Polaris](/docs/polaris/working-with-other-products.md), [StrikeQL across products](/docs/strikeql/products.md)

## Frontier detection content in Atlas

Frontier provides the content pack **AI/LLM Attack Detection Pack**. Atlas installs it as an Atlas pack whose Detection Rules start turned off, so you choose which ones run. Its rules read Frontier gateway Telemetry.

- Platform: [Content packs on the platform](administration/content-packs.md)

## Shared platform services

| Service | What every product shares |
| --- | --- |
| Sign-in, tenants and roles | One sign-in, one set of users, groups and roles per tenant, one list of permissions. See [Realms and scopes](concepts/realms-and-scopes.md). |
| Licensing | One License for the deployment, and the same lock screens in every product. See [Licensing states](concepts/licensing-states.md). |
| Notifications | One bell and one notification center for every product. See [Read and manage notifications](notifications/notification-center.md). |
| Approvals | One inbox for approval requests. See [Approve or reject a request](approvals/decide-a-request.md). |
| Audit | Every change made in the Console is recorded. See [Review the audit trail](administration/review-the-audit-trail.md). |
| Search | One search box across pages and records of every product. See [Console layout and navigation](concepts/console-layout.md#search-the-console). |
| StrikeQL | Atlas Discover, Forecast Explore, Polaris investigations and the Frontier AI IoC search all use StrikeQL. See [StrikeQL across products](/docs/strikeql/products.md). |
| Vela | The assistant is a click away on every product page. See [Ask Vela from the Console](vela/ask-vela.md). |

## Next steps

- [Getting started](getting-started.md)
- [Node roles](reference/node-roles.md)
- [StrikeQL across products](/docs/strikeql/products.md)
- [Vela across consoles](/docs/vela/vela-across-products.md)
