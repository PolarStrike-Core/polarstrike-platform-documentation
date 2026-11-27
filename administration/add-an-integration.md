---
description: "Add a notification, ticketing, event output, discovery or AI provider integration from the Catalog, test it, and disable or remove it."
tags: [Platform, Administration, Integrations]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Add an integration from the Catalog

**Management** > **Catalog** holds every integration of the platform: notification channels, SIEM outputs, ticketing, discovery sources and AI providers. Identity providers and email are configured under Management, not here. See [Configure OIDC single sign-on](../identity/configure-oidc.md) and [Configure email delivery](configure-smtp.md).

## Before you begin

- `integrations:catalog:read` to open **Catalog** and `integrations:read` to list installed integrations. Adding and enabling need `integrations:install`, editing needs `integrations:configure`, disabling needs `integrations:disable`, testing needs `integrations:test` and removing needs `integrations:delete`. See [Permissions](../reference/permissions.md).
- The credential the connector needs, stored as a secret. See [Store and rotate secrets](manage-secrets.md).

## Add the integration

1. Open **Management** > **Catalog**. The **Marketplace** tab is selected.
2. Find the connector with **Search connectors**, or filter by **Category**, **Type** and **Status**.
3. Select the connector card. A card showing **Add →** opens the add form. A built-in connector showing **Configure →** opens its own editor.
4. Enter a **Name** that is unique for this connection.
5. Fill in the connector's fields, and choose each required secret in its secret picker.
6. Select **Add integration**. The Console shows **Integration added**.

The **Installed** tab lists the connection with its **Name**, **Type**, **Status** and **Health**.

| Type | Connectors in the catalog |
| --- | --- |
| Notification | Slack, Microsoft Teams, PagerDuty, Opsgenie, Discord, Mattermost, Telegram |
| Ticketing | Jira, ServiceNow, Zendesk, GitHub Issues, GitLab |
| Event output | Splunk HEC, Elasticsearch, Datadog, Microsoft Sentinel, Sumo Logic, Syslog / CEF |
| Discovery | HashiCorp Vault PKI, Kubernetes, Qualys |
| AI provider | OpenAI, Anthropic, Azure OpenAI (beta), Amazon Bedrock (beta) |

A card marked **Planned** is not available and cannot be selected. A card marked **Available** needs its connector type enabled on the Control Plane first.

## Test, disable or remove the integration

Select the connection on **Installed**. The detail panel shows **Overview** and **Recent deliveries**, with these actions:

- **Test** sends a test delivery for an event output connector. The Console shows **Test delivered (HTTP {code})** or **Test failed: {error}**.
- **Disable** stops sending and receiving. **Enable** resumes.
- **Edit** opens the form. Save with **Save changes**.
- **Remove** deletes the configuration and its delivery routing. Confirm with **Remove**.

## Errors

| Code | Meaning |
| --- | --- |
| `INTEGRATION_NAME_TAKEN` | Another connection has this name. |
| `INTEGRATION_PACKAGE_UNAVAILABLE` | The connector is planned and cannot be installed. |
| `INTEGRATION_NOT_GENERIC` | A built-in connector uses its own editor. |
| `INTEGRATION_REQUIRED_SECRET_MISSING` | A required secret was not chosen. |
| `INTEGRATION_SECRET_REF_NOT_FOUND` | The referenced secret does not exist. |
| `INTEGRATION_DISABLED` | The connection is disabled. Enable it first. |
| `INTEGRATION_TEST_UNSUPPORTED` | The connector has no test. |

## Next steps

- [Store and rotate secrets](manage-secrets.md)
- [Set your notification preferences](../notifications/notification-preferences.md)
- [Cross-product features](../cross-product-features.md)
