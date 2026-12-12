---
description: "Check what a deployment needs before you set up the platform: the installed Control Plane, network paths, a License, email and installers, and who does what."
tags: [Platform, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-12-08"
---

# Before you begin

The platform pages assume an installed Control Plane and a few decisions made in advance. Check each item before you follow [Getting started](getting-started.md).

## What the deployment needs

| You need | Why | Read |
| --- | --- | --- |
| An installed Control Plane | Everything else runs on it. Download the release for your operating system from PolarStrike Cloud and check it before you install it. The release carries the matching Node and Indexer installers. | [Download a release](https://polarstrike.com/docs/platform/deployment/downloads) on the PolarStrike website |
| A browser that reaches the Control Plane | The Console, the API and the API reference are all served from the Control Plane's own address. | [API reference](reference/api.md) |
| A network path from each host to the Control Plane | Every Node and Indexer host must reach the enrollment address shown in the **Add Node** or **Add Indexer** sheet. | [How enrollment works](concepts/how-enrollment-works.md) |
| A License, or a plan for the trial | A new deployment runs a 28-day built-in trial. To keep the products running afterwards, get your organization's License from PolarStrike Cloud. | [Licensing states](concepts/licensing-states.md) |
| An email relay | Invitations, password reset links, emailed sign-in codes and email notifications need it. | [Configure email delivery](administration/configure-smtp.md) |
| Published installers | **Add Node** and **Add Indexer** offer only releases that are published on the Control Plane and signed by PolarStrike. | [Publish installer artifacts](infrastructure/publish-installers.md) |

## Who does what

| Work | Where it happens | Usually done by |
| --- | --- | --- |
| The first administrator, deployment configuration, the License, email delivery, software, creating and deleting tenants | **Platform administration** | Someone with the built-in **Platform administrator** role |
| Users, groups, roles, identity providers, API keys, Nodes and Indexers of one tenant | Inside that tenant | A tenant administrator: someone with the built-in **Realm administrator** role |
| Notifications, approvals, your own account, Vela | Inside your tenant | Everyone |

A permission names one thing a person may do, written as an area and an action, for example `nodes:manage`. The Console hides what you may not use, and the Control Plane refuses an action you are not allowed to take. See [Permissions](reference/permissions.md) and [Realms and scopes](concepts/realms-and-scopes.md).

## Next steps

- [Getting started](getting-started.md)
- [Create the first administrator](account/create-the-first-administrator.md)
- [Console layout and navigation](concepts/console-layout.md)
