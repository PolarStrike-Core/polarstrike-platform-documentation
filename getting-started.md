---
description: "Follow the steps from the first sign-in on a new deployment to a product that shows real data, in the order the platform needs them."
tags: [Platform, Getting started]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Getting started

A new deployment has no administrator, no users, no Nodes and no Indexers. Follow these steps in order. Each step depends on the ones before it, and each links to the page that documents it in full.

## Before you begin

- A Control Plane installed from a PolarStrike release, reachable from your browser. See [Before you begin](before-you-begin.md).
- Access to the host that will run your first Node and the host that will run your first Indexer. See [How enrollment works](concepts/how-enrollment-works.md).
- Your organization license from PolarStrike Cloud, or the decision to start on the built-in trial. See [Licensing states](concepts/licensing-states.md).

## 1. Create the first administrator and sign in

Open `/console` on the Control Plane origin. On a new deployment the Console opens **Set up PolarStrike**. Create the administrator account, then sign in with it.

See [Create the first administrator](account/create-the-first-administrator.md) and [Sign in to the Console](account/sign-in.md).

## 2. Protect your account

Open **Account** from the user menu and add a second step in **Sign-in methods**: a passkey, an authenticator app or an email code. Download the recovery codes.

See [Set up multi-factor authentication](account/set-up-mfa.md).

## 3. Configure email delivery

Open **Management** > **Email (SMTP)**. Save the relay, then select **Send test email** or **Verify connection**. Invitations, password reset links and email codes stay unavailable until the relay is verified.

See [Configure email delivery](administration/configure-smtp.md).

## 4. Create realms, users and roles

A realm, called a tenant on the **Tenants** page, is the security boundary for identities and data. Create the tenants you need at platform scope, switch to a tenant, then add users and grant them roles. To sign users in through your identity provider, configure OIDC, SAML or LDAP.

See [Realms and scopes](concepts/realms-and-scopes.md), [Create a tenant](realms/create-a-tenant.md), [Add a user](identity/add-a-user.md), [Assign a role](identity/assign-a-role.md) and [Configure OIDC single sign-on](identity/configure-oidc.md).

## 5. Apply the license

A new deployment runs a built-in trial of 28 days. The Licensing page header reads **Built-in trial** and the license banner shows the days remaining. To run beyond the trial, import the license document issued to your organization, or activate online with an activation code.

See [Licensing states](concepts/licensing-states.md) and [Import a license](administration/import-a-license.md).

## 6. Publish installer artifacts

Open **Management** > **Software** and check **Installer artifacts**. Add Node and Add Indexer offer only publisher-verified releases. If the table shows **No releases published**, publish the Node and Indexer packages of your release first.

See [Publish installer artifacts](infrastructure/publish-installers.md).

## 7. Enroll an Indexer

Atlas and Forecast store their Indexes on Indexers. Open **Infrastructure** > **Indexers** and select **Add Indexer**. Choose the owning product, run the join command on the Indexer host, and wait for **Indexer connected!**

See [Enroll an Indexer](infrastructure/enroll-an-indexer.md).

## 8. Create a Node Policy and enroll a Node

A Node runs the roles its Node Policy publishes. For one host that collects Atlas Telemetry, scans with Keystone and protects AI traffic with Frontier, create a Node Policy with the roles `collector`, `scanner`, `gateway`, `engine` and `ingestor`, and publish it. Then open **Infrastructure** > **Nodes**, select **Add Node**, choose the policy and run the join command on the host.

See [Node roles](reference/node-roles.md), [Create and publish a Node Policy](infrastructure/publish-a-node-policy.md) and [Enroll a Node](infrastructure/enroll-a-node.md).

## 9. Install content packs

Atlas installs content packs. A pack bundles the pipelines, Data Views, Detection Rules, lookups, macros, dashboards and reports for a source or a use case. Every realm starts with `atlas-essentials`. Open **Atlas** > **Packs** and install the packs for your sources, for example `windows-security-ingest` for Windows Security events or `linux-auditd` for Linux audit records.

See [Content packs on the platform](administration/content-packs.md) and the [Atlas documentation](/docs/atlas).

## 10. Open a product

Open the app switcher at the top of the navigation and choose a product. The switcher lists only products that are installed and licensed. For a first search, open **Atlas** > **Discover** and run a StrikeQL query over the Telemetry your Node sends.

See [Console layout and navigation](concepts/console-layout.md) and the [StrikeQL quickstart](/docs/strikeql/guides/getting-started.md).

{% hint style="success" %}
The deployment is ready when **Infrastructure** > **Nodes** shows your Node with health `healthy` and **Policy application** reads **Reported applied**, and Discover returns events from it.
{% endhint %}

## Next steps

- [Cross-product features](cross-product-features.md)
- [Run an access review](identity/run-an-access-review.md)
- [Update Nodes, Indexers and the Control Plane](infrastructure/update-software.md)
