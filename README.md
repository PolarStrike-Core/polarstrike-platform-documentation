---
description: "Learn what the PolarStrike platform gives every product, and where to start on a new deployment."
tags: [Platform, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Platform overview

The platform is the Control Plane and the parts of the Console that every product shares: sign-in, your account, tenants, users and roles, identity providers, Nodes and Indexers, settings and secrets, notifications, approvals, the License, the audit trail and the Vela assistant. Platform administrators use it to run the deployment. Tenant administrators use it to manage the people and the hosts of their tenant. Everyone meets it when they sign in, switch tenant, read a notification or decide an approval.

1. **Node collects.** A Node is a host that runs the roles its Node Policy gives it, such as the Atlas collector or the Keystone scanner, and sends Telemetry.
2. **Indexer stores.** An Indexer keeps the Indexes of the product that owns it, Atlas or Forecast, and answers searches over them.
3. **Product analyzes.** Each product works on that data: Detection Rules, hunts, scans, intelligence.
4. **You act.** Alerts, cases, investigations and approvals reach the people who handle them, in the Console.

Underneath, the Control Plane decides who may do what, which Node runs which roles, and what the License allows. Nodes and Indexers join it with an install token, one per host or one for many hosts, and then prove who they are with their own certificate. See [How enrollment works](concepts/how-enrollment-works.md).

## Start here

| You want to | Read |
| --- | --- |
| Set up a new deployment, step by step | [Getting started](getting-started.md) |
| Check what you need before you start | [Before you begin](before-you-begin.md) |
| Find your way around the Console | [Console layout and navigation](concepts/console-layout.md) |
| Understand tenants and Platform administration | [Realms and scopes](concepts/realms-and-scopes.md) |
| See what the products do together | [Cross-product features](cross-product-features.md) |

## How this space is organized

| Group | Covers |
| --- | --- |
| Sign in and your account | The first administrator, signing in, password reset, two-step sign-in, your profile and preferences, your sessions |
| Realms | Switching between tenants and Platform administration, creating, offboarding and deleting tenants |
| Identity and access | Who has access, users, groups, roles, OIDC, SAML, LDAP, SCIM, API keys, service accounts, access reviews |
| Infrastructure | Installers, Nodes, Node Policies, Indexers, updates, replicas, Smart LLM Pools |
| Administration | Configuration, the Security Policy, scoped settings, secrets, email, integrations, the License, jobs, the audit trail, content packs |
| Notifications, approvals and Vela | The notification center, preferences, broadcasts, the approvals inbox, the assistant |
| Reference | Permissions, Node roles, data tables, notification content, error codes, the API |

## Next steps

- [Getting started](getting-started.md)
- [Console layout and navigation](concepts/console-layout.md)
- [StrikeQL](/docs/strikeql)
- [Vela](/docs/vela)
