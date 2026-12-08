---
description: "Find a connector in the integration Catalog, add it with its secret, then test, disable or remove the connection."
tags: [Platform, Administration, Integrations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Add an integration from the Catalog

**Integrations**, **Catalog** holds every connector of the platform: notification and collaboration tools, SIEM and observability outputs, ticketing, discovery sources, AI providers and more. Identity providers and email are set up elsewhere. See [Configure OIDC single sign-on](../identity/configure-oidc.md) and [Configure email delivery](configure-smtp.md).

## Before you begin

- The tenant selected in the scope menu. A connection is added inside a tenant. See [Realms and scopes](../concepts/realms-and-scopes.md).
- The credential the connector needs, stored as a secret. See [Store and rotate secrets](manage-secrets.md).

## Find a connector

<figure><picture><source srcset="../.gitbook/assets/platform-ops-integrations-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-integrations.webp" alt="The integration Catalog with the Marketplace and Installed tabs, the search box and the connector cards grouped by category"></picture><figcaption><p>The integration Catalog</p></figcaption></figure>

1. **Marketplace** lists every connector, grouped by category, with filters for **Type**, **Used for**, **Availability** and **Secrets**. **Installed** lists the connections of the tenant, with their name, type, status and health.
2. **Search connectors**: finds a connector by name, vendor or what it does.
3. **Slack**: one connector card. Each card shows what the connector is used for, whether it **Needs a secret**, and how many connections the tenant has.

A card can also say **On the roadmap, not available yet**, **Enable this type on the Control Plane first**, or that it is set up in Administration. Those cards cannot be added here.

## Add the connection

1. Select a card that is ready to add.
2. Enter the connection's name. It must be unique in the tenant, for example `Slack production`.
3. Fill in the connector's fields, and choose each secret it needs from the stored secrets.
4. Select **Add integration**.

The connection appears on **Installed**. Its secret is stored encrypted; the connection keeps only a reference to it.

## Test, disable or remove a connection

Select the connection on **Installed** to open it. It shows its overview and its recent deliveries, with these actions:

| Action | What it does |
| --- | --- |
| **Test** | Sends a test delivery, for a connector that supports one. |
| **Disable** | Stops sending and receiving. **Enable** resumes. |
| **Edit** | Opens the form. Save with **Save changes**. |
| **Remove** | Deletes the connection and where it delivers. Confirm to remove it. |

## Who can do what

| You want to | Permission |
| --- | --- |
| Open the Catalog | `integrations:catalog:read` |
| See the tenant's connections | `integrations:read` |
| Add or enable a connection | `integrations:install` |
| Edit a connection | `integrations:configure` |
| Test a connection | `integrations:test` |
| Disable a connection | `integrations:disable` |
| Remove a connection | `integrations:delete` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Enter a unique name for this connection." | Another connection has this name. | Choose another name. |
| "Adding needs the integrations:install permission" | You can browse the Catalog but not add to it. | Ask an administrator. |
| "Added inside a tenant: open it from the scope menu" | You work in Platform administration. | Choose the tenant in the scope menu, then add the connection. |
| A connection stops delivering | Its secret was revoked or expired, or the service refused it. | Open the connection, check its recent deliveries, and choose a valid secret. |

## Next steps

- [Store and rotate secrets](manage-secrets.md)
- [Set your notification preferences](../notifications/notification-preferences.md)
- [Cross-product features](../cross-product-features.md)
