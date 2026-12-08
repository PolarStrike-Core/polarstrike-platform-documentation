---
description: "Follow the steps from the first sign-in on a new deployment to a product that shows real data, in the order the platform needs them."
tags: [Platform, Getting started]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Getting started

A new deployment has no administrator, no users, no Nodes and no Indexers. Follow these steps in order: each one needs the ones before it, and each links to the page that explains it in full.

Some steps change the deployment itself and happen in **Platform administration**; the others happen inside a tenant. The scope menu at the top right switches between them. See [Switch realm or platform scope](realms/switch-scope.md).

## Before you begin

- A Control Plane installed from a PolarStrike release, which your browser can reach. See [Before you begin](before-you-begin.md).
- Access to the host that will run your first Indexer and the host that will run your first Node.
- The License issued to your organization, or the decision to start on the built-in trial.

## 1. Create the first administrator

Open the Console address of your Control Plane. On a new deployment it shows **Set up PolarStrike**. Create the administrator account, then sign in with it.

See [Create the first administrator](account/create-the-first-administrator.md) and [Sign in to the Console](account/sign-in.md).

## 2. Protect your account

Open the user menu, select **Account** and go to **Sign-in methods**. Add a passkey or an authenticator app, then download recovery codes.

See [Set up multi-factor authentication](account/set-up-mfa.md).

## 3. Set up email delivery

In **Platform administration**, open **Email (SMTP)**. Save the relay and send a test email. Invitations, password reset links and emailed sign-in codes wait until email delivery works.

See [Configure email delivery](administration/configure-smtp.md).

## 4. Create tenants and add people

A tenant holds people and their data apart from every other tenant. In **Platform administration**, open **Identity & Access**, **Tenants**, and create the tenants you need. Then switch to a tenant, add users and give them roles. To let people sign in with your company account, add an OIDC, SAML or LDAP provider.

See [Realms and scopes](concepts/realms-and-scopes.md), [Create a tenant](realms/create-a-tenant.md), [Add a user](identity/add-a-user.md), [Assign a role](identity/assign-a-role.md) and [Configure OIDC single sign-on](identity/configure-oidc.md).

## 5. Apply the License

A new deployment runs a built-in trial of 28 days, and a strip under the top bar counts the days left. In **Platform administration**, open **Licensing** to import the License issued to your organization or to activate it.

See [Licensing states](concepts/licensing-states.md) and [Import a license](administration/import-a-license.md).

## 6. Publish the installers

In **Platform administration**, open **Software**. **Add Node** and **Add Indexer** offer only releases that are published there and signed by PolarStrike. If none is published yet, publish the Node and Indexer packages of your release.

See [Publish installer artifacts](infrastructure/publish-installers.md).

## 7. Enroll an Indexer

Atlas and Forecast keep their data on Indexers. In your tenant, open **Infrastructure**, **Indexers** and select **Add Indexer**. Choose the product that will own it, run the join command on the host and wait until the sheet says it connected.

See [Enroll an Indexer](infrastructure/enroll-an-indexer.md).

## 8. Create a Node Policy and enroll a Node

A Node runs the roles its Node Policy gives it. For a host that collects Telemetry for Atlas, scans with Keystone and protects AI traffic with Frontier, create a Node Policy with the roles `collector`, `scanner`, `gateway`, `engine` and `ingestor` and publish it. Then open **Infrastructure**, **Nodes**, select **Add Node**, choose the policy and run the join command on the host.

See [Node roles](reference/node-roles.md), [Create and publish a Node Policy](infrastructure/publish-a-node-policy.md) and [Enroll a Node](infrastructure/enroll-a-node.md).

## 9. Install content packs

A content pack brings what Atlas needs for one source or one use: how to read the data, Data Views, Detection Rules, dashboards and reports. In Atlas, open **Data Ingest**, **Packs** and install the packs for your sources, for example Windows Security events or Linux audit records.

See [Content packs on the platform](administration/content-packs.md) and the [Atlas documentation](/docs/atlas).

## 10. Run a first search

Open the product switcher at the top of the navigation and choose Atlas. Open **Discover** and search the Telemetry your Node sends.

See [Console layout and navigation](concepts/console-layout.md) and the [StrikeQL quickstart](/docs/strikeql/guides/getting-started.md).

{% hint style="success" %}
The deployment is ready when **Infrastructure**, **Nodes** shows your Node as healthy with its policy applied, and Discover returns its events.
{% endhint %}

## Next steps

- [Cross-product features](cross-product-features.md)
- [Run an access review](identity/run-an-access-review.md)
- [Update Nodes, Indexers and the Control Plane](infrastructure/update-software.md)
