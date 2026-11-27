---
description: "See every feature that connects two or more PolarStrike products on one platform, what flows between them, and which products and permissions each one needs."
tags: [Platform, Cross-product, Integration]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Cross-product features

PolarStrike is one platform with several product consoles. The products share one Control Plane, one identity system and one Node binary, and several of them exchange data directly. This page lists each connection that exists in the product today, what flows, and where each product documents its side.

<figure><picture><source srcset=".gitbook/assets/platform-cross-product-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/platform-cross-product.svg" alt="Forecast sends packages and rules to Atlas and receives promoted indicators, verdicts and requests. Atlas sends alerts to Polaris and receives triage status. Frontier promotes AI IoCs to Forecast. One Node runs the Atlas collector, Keystone scanner and Frontier gateway, engine and ingestor roles and sends Telemetry to Atlas Indexes. Sign-in, realms, roles, licensing, notifications, approvals, audit, global search and the Vela launcher are shared by every product."></picture><figcaption><p>The data that moves between products, and what every product shares.</p></figcaption></figure>

## At a glance

| Feature | Products | What flows |
| --- | --- | --- |
| [One Node for several products](#one-node-for-several-products) | Atlas, Keystone, Frontier, Polaris, Breaker | One Node Policy assigns roles of several products to one host |
| [Indexers owned by a product](#indexers-owned-by-a-product) | Atlas, Forecast, Frontier | Indexes on Atlas or Forecast Indexers; Frontier Telemetry in Atlas Indexes |
| [Atlas alerts in Polaris](#atlas-alerts-in-polaris) | Atlas, Polaris | Atlas alerts to Polaris, triage status back to Atlas |
| [Forecast intelligence in Atlas](#forecast-intelligence-in-atlas) | Forecast, Atlas | Packages, Detection Rules, indicator enrichment, alert matches, requests |
| [Promote into Forecast](#promote-into-forecast) | Atlas, Frontier, Forecast | Observables and AI IoCs become Forecast indicators |
| [Indicators enforced on the gateway](#indicators-enforced-on-the-gateway) | Forecast, Frontier, Atlas | Indicators to gateway Nodes, threat matches to Atlas playbooks |
| [Forecast and Atlas in Polaris investigations](#forecast-and-atlas-in-polaris-investigations) | Polaris, Forecast, Atlas | Indicator lookups and StrikeQL searches during investigations |
| [Frontier detection content in Atlas](#frontier-detection-content-in-atlas) | Frontier, Atlas | A content pack with disabled Detection Rules |
| [Shared platform services](#shared-platform-services) | Every product | Identity, licensing, notifications, approvals, audit, search, StrikeQL, Vela |

## One Node for several products

A Node runs the roles its Node Policy publishes. The roles come from the products: `collector` (Atlas), `scanner` (Keystone), `gateway`, `engine` and `ingestor` (Frontier), `executor` (Polaris) and `breaker` (Breaker). One host can run the Atlas `collector`, the Keystone `scanner` and the three Frontier roles together. Four product pairs cannot share a host: Breaker and Keystone, Breaker and Frontier, Breaker and Polaris, Frontier and Polaris.

In the Node Policy editor, the **Core** tab holds the **Node roles** cards, and each included product adds its own tab with its role settings. A role appears only when its product is licensed.

- Platform: [Create and publish a Node Policy](infrastructure/publish-a-node-policy.md), [Node roles](reference/node-roles.md)
- Products: [Frontier](/docs/frontier/working-with-other-products.md), [Breaker](/docs/breaker/working-with-other-products.md), [Polaris](/docs/polaris/working-with-other-products.md), [Keystone](/docs/keystone/working-with-other-products.md), [Atlas](/docs/atlas/working-with-other-products.md)

## Indexers owned by a product

Only Atlas and Forecast own Indexers, and ownership is permanent. Atlas seeds the Indexes `main`, `internal`, `metrics`, `audit` and `alerts`. Frontier adds the Atlas-owned Index `security` with the Data View **Security**. Forecast keeps `forecast-intelligence`, `forecast-source-records`, `forecast-observations`, `forecast-activity` and `forecast-queue`.

A Frontier Node writes its gateway, engine and ingestor Telemetry into Atlas Indexes: requests to `main`, decisions to `security`, and Node audit records, including AI IoCs, to `audit`. Every Node writes its logs and metrics to `internal` and `metrics`. Polaris, Keystone and Breaker own no Telemetry Indexes.

- Platform: [Enroll an Indexer](infrastructure/enroll-an-indexer.md), [Manage an Indexer](infrastructure/manage-an-indexer.md)

## Atlas alerts in Polaris

Polaris reads Atlas Detection Rule alerts through its built-in SIEM connector of kind `atlas`, named **PolarStrike Atlas**. Create an API key with the preset **Polaris Atlas connector key**, which grants the scopes `internal:alerts:read` and `internal:alerts:write`. Then open **Polaris** > **SIEM Connectors** > **Browse marketplace**, choose **PolarStrike Atlas** and select **Connect**.

Polaris pulls alerts in pages of 200 and opens or joins investigations. When an analyst triages an alert in Polaris, Polaris writes the status back to Atlas.

- Platform: [Create an API key](identity/create-an-api-key.md)
- Products: [Connect Atlas to Polaris](/docs/polaris/siem-connectors/connect-atlas.md), [Polaris](/docs/polaris/working-with-other-products.md)

## Forecast intelligence in Atlas

Use the workflow that fits the intelligence you want an Atlas analyst to receive.

| Lane | Where it starts | What Atlas does |
| --- | --- | --- |
| Intelligence package | Forecast **Sharing**, a destination of type PolarStrike product | Lists it on **Received Intelligence** |
| Hunt package | Forecast **Sharing**, package kind **Hunt package** | Creates a planned hunt with a StrikeQL query |
| Detection proposal | Forecast **Sharing**, package kind **Detection proposal** | Creates a disabled draft Detection Rule tagged `forecast-package` |
| Watch in SIEM | Forecast indicators, **Watch in SIEM** | Creates a disabled Detection Rule tagged `forecast-intel` |
| Live Windows account SID rule | Forecast indicators, **Watch in SIEM** then **Configure live account SID rule** | Opens an Atlas rule for exact Windows account SIDs in eligible Security events. Its matches follow the realm’s published lookup. |
| Indicator enrichment | Automatic | Looks up `dst_endpoint.ip` in `forecast_indicators` and adds the selected Forecast indicator ID, type, severity, confidence, verdict and TLP marking. |
| Alert matches | Automatic on the Atlas alert detail | Shows **Threat intelligence** with Forecast indicators that match the alert |

Atlas also asks Forecast questions through **Intelligence requests** on alerts, cases, incidents and Discover documents. Forecast answers them under **Sharing** > **Product requests**.

- Products: [Forecast and Atlas](/docs/forecast/other-products/atlas.md), [Atlas](/docs/atlas/working-with-other-products.md), [Hunt for Forecast indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md)

## Promote into Forecast

| From | Action | Result in Forecast |
| --- | --- | --- |
| Atlas alert detail | **Promote to indicators** | One indicator per selected observable, staged or published |
| Frontier **Inspection** > **AI IoCs** | **Promote** | One indicator of type `sha256` or `ai_prompt_attack`, tagged `ai-firewall` and `ai_ioc` |
| Atlas SOAR playbook | The step **Add indicator** | One indicator with the provenance `atlas_soar_step` |

Promoting needs `forecast:manage`. Publishing a promoted indicator needs `forecast:publish`. When an analyst closes an Atlas alert raised by a Forecast-authored rule, the verdict also reaches Forecast, and alerts from those rules report sightings.

- Products: [Promote an AI IoC to Forecast](/docs/frontier/inspection/promote-an-ai-ioc.md), [Forecast and other products](/docs/forecast/other-products/README.md)

## Indicators enforced on the gateway

Forecast **Settings** > **Integrations** > **Node push-back** sends up to 5,000 indicators to Nodes in the policy bundle. The Frontier `gateway` role matches traffic against them inline. On a match the Node posts a threat match to Atlas, where playbooks with the trigger **On threat match** run and a sighting is reported to Forecast.

- Products: [Forecast, Frontier and Polaris](/docs/forecast/other-products/frontier-and-polaris.md), [Frontier](/docs/frontier/working-with-other-products.md)

## Forecast and Atlas in Polaris investigations

Polaris investigations look up published, unrevoked Forecast indicators. Choose the source in **Polaris** > **Settings** > **Threat intelligence** > **Mode**: **Auto (Forecast when present, local otherwise)**, **Forecast-managed (feeds, scoring, decay)** or **Local (analyst-managed indicators)**. In Forecast-managed mode the Polaris **Threat Intel** page is read-only.

The Polaris AI analyst also searches Atlas Telemetry with StrikeQL, and each investigation step shows the query it ran.

- Products: [Polaris](/docs/polaris/working-with-other-products.md), [StrikeQL across products](/docs/strikeql/products.md)

## Frontier detection content in Atlas

Frontier provides the content pack **AI/LLM Attack Detection Pack** 1.0.0. Atlas turns it into an Atlas pack whose Detection Rules start disabled. The Atlas pack `ai-llm-security-app` reads Frontier gateway Telemetry.

- Platform: [Content packs on the platform](administration/content-packs.md)

## Shared platform services

| Service | What every product shares |
| --- | --- |
| Identity and realms | One sign-in, one set of users, groups and roles per realm, one permission catalog. See [Realms and scopes](concepts/realms-and-scopes.md). |
| Licensing | One license entitles each product, and the same lock screens apply to all. See [Licensing states](concepts/licensing-states.md). |
| Notifications | One notification center and bell for every product. See [Read and manage notifications](notifications/notification-center.md). |
| Approvals | One inbox for Atlas and Forecast approval requests. See [Approve or reject a request](approvals/decide-a-request.md). |
| Audit | Every change made through the Console is audited, and the `audit` Index is searchable in Atlas Discover. See [Review the audit trail](administration/review-the-audit-trail.md). |
| Global search | One search box across Atlas, Frontier, Polaris and Management objects. Forecast routes use Forecast's own search. See [Console layout and navigation](concepts/console-layout.md). |
| StrikeQL | Atlas Discover, Forecast Explore, Polaris investigations and Frontier AI IoC search run StrikeQL. See [StrikeQL across products](/docs/strikeql/products.md). |
| Vela | The Vela launcher is on every product page. Atlas provides its tools. See [Vela across consoles](/docs/vela/vela-across-products.md). |

## Related

- [Getting started](getting-started.md)
- [Node roles](reference/node-roles.md)
- [StrikeQL across products](/docs/strikeql/products.md)
- [Vela across consoles](/docs/vela/vela-across-products.md)
