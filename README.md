---
description: "Learn what the PolarStrike platform provides to every product console and where to start on a new deployment."
tags: [Platform, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Platform overview

The PolarStrike platform is the Control Plane and the parts of the Console that every product shares: sign-in and multi-factor authentication, realms, users, roles and identity providers, Nodes and Indexers with their policies and updates, settings and secrets, notifications, approvals, licensing, audit and the Vela assistant. Platform administrators use it to run the deployment. Realm administrators use it to manage the people and infrastructure of their realm. Every Console user meets it when they sign in, switch realm, read a notification or decide an approval.

## Start here

1. [Getting started](getting-started.md): the order to follow from the first sign-in to a working product.
2. [Before you begin](before-you-begin.md): what the deployment needs before you configure it.
3. [Console layout and navigation](concepts/console-layout.md): the top bar, the app switcher, global search and the banners.
4. [Realms and scopes](concepts/realms-and-scopes.md): how realms separate data and how permissions apply.
5. [Cross-product features](cross-product-features.md): what the products do together on one platform.

## Prerequisites

| You need | Documented in |
| --- | --- |
| An installed Control Plane that your browser can reach | [Before you begin](before-you-begin.md) |
| The first administrator account | [Create the first administrator](account/create-the-first-administrator.md) |
| A license or the built-in trial | [Licensing states](concepts/licensing-states.md), [Import a license](administration/import-a-license.md) |
| A verified SMTP relay for invitations, password resets and email codes | [Configure email delivery](administration/configure-smtp.md) |
| Published installer artifacts before you enroll Nodes or Indexers | [Publish installer artifacts](infrastructure/publish-installers.md) |

## How the platform fits together

<figure><picture><source srcset=".gitbook/assets/platform-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/platform-overview.svg" alt="The Console at /console calls the Control Plane API. The Control Plane holds identity, licensing, notifications, policies, enrollment, releases and replicas. Nodes run product roles and send Telemetry to Indexers owned by Atlas or Forecast."></picture><figcaption><p>The Console, the Control Plane, Nodes and Indexers.</p></figcaption></figure>

The Console runs at `/console` on the Control Plane origin. Every page calls the Control Plane API under `/api/v1`. The API reference is at `/api/docs`. See [API reference](reference/api.md).

A Node is a host that runs the roles its Node Policy assigns, such as the Atlas `collector`, the Keystone `scanner` or the Frontier `gateway`. An Indexer stores and searches the Indexes of the product that owns it, Atlas or Forecast. Both enroll with a one-time token and then authenticate to the Control Plane with their own identity certificate. See [How enrollment works](concepts/how-enrollment-works.md).

## How this space is organized

| Group | Covers |
| --- | --- |
| Sign in and your account | First administrator, sign-in, password reset, MFA, profile, sessions |
| Realms | Scope switching, tenant creation, offboarding and deletion |
| Identity and access | Users, groups, roles, OIDC, SAML, LDAP, SCIM, API keys, service accounts, access reviews |
| Infrastructure | Installers, Nodes, Node Policies, Indexers, Indexer Policies, updates, replicas, Smart LLM Pools |
| Administration | Configuration, Security Policy, scoped settings, secrets, email, integrations, licensing, jobs, audit, packs |
| Notifications, approvals and Vela | The notification center, preferences, broadcasts, the approvals inbox, the assistant |
| Reference | Permissions, Node roles, data tables, notification content, error codes, API |

## Related

- [Getting started](getting-started.md)
- [StrikeQL](/docs/strikeql)
- [Vela](/docs/vela)
