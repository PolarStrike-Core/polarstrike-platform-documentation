---
description: "Check what a deployment needs before you configure the platform: the installed Control Plane, network paths, a license, email and installers."
tags: [Platform, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Before you begin

The platform pages assume an installed Control Plane and a few decisions made in advance. Check each item before you follow [Getting started](getting-started.md).

## Before you begin

- **An installed Control Plane.** Download the release for your operating system from PolarStrike Cloud and verify it. The Control Plane release includes the compatible Node and Indexer artifacts. See [Download a release](https://polarstrike.com/docs/platform/deployment/downloads) on the PolarStrike website.
- **A browser that reaches the Control Plane origin.** The Console runs at `/console`, the API at `/api/v1` and the API reference at `/api/docs`, all on the same origin. See [API reference](reference/api.md).
- **Network paths for Nodes and Indexers.** Each host must reach the Control Plane enrollment URL shown in the Add Node or Add Indexer sheet. See [How enrollment works](concepts/how-enrollment-works.md).
- **A license decision.** A new deployment runs a 28-day built-in trial of the available products. To keep products running, retrieve your organization license from PolarStrike Cloud. See [Licensing states](concepts/licensing-states.md) and [Product activation](https://polarstrike.com/docs/platform/licensing) on the PolarStrike website.
- **An SMTP relay.** Invitations, password reset links, email codes and email notifications need a verified relay. See [Configure email delivery](administration/configure-smtp.md).
- **Published installers.** Add Node and Add Indexer offer only publisher-verified releases that are published on the Control Plane. See [Publish installer artifacts](infrastructure/publish-installers.md).

## Who does what

| Task | Scope | Typical role |
| --- | --- | --- |
| First administrator, deployment configuration, license documents, tenant creation and deletion | Platform | Platform administrator with platform roles |
| Users, groups, roles, identity providers, Nodes, Indexers in a realm | Realm | Realm administrator, for example the built-in `realm_owner` |
| Notifications, approvals, account settings, Vela | Realm | Every Console user |

A permission is written `resource:action`, for example `nodes:manage`. The Console hides a navigation item when you lack its permission, and the Control Plane refuses an action you are not permitted to take. See [Permissions](reference/permissions.md) and [Realms and scopes](concepts/realms-and-scopes.md).

## Next steps

- [Getting started](getting-started.md)
- [Create the first administrator](account/create-the-first-administrator.md)
- [Console layout and navigation](concepts/console-layout.md)
