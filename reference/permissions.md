---
description: "Look up the platform permissions that gate each Console area, the actions they allow, and the built-in roles."
tags: [Platform, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-08"
---

# Permissions

A permission names one action on one resource, written as the resource, a colon, and the action, for example `users:read`. This page lists the platform permissions by Console area and the built-in roles. **Identity & Access**, **Permissions** shows the complete catalog of your deployment, product permissions included, with each permission's **Domain**, **Risk** and what it governs.

Product permissions are listed in each product's space.

## Identity and access

| Permission | Allows |
| --- | --- |
| `users:read` | View users and the Access overview |
| `users:create` | Create users, reset passwords and two-step sign-in, clear lockouts, force a password change, end all sessions |
| `users:update` | Edit users and their group memberships |
| `users:disable` | Disable users |
| `users:delete` | Delete users, end a single session |
| `groups:read`, `groups:manage` | View groups; create and delete them and change their members and roles |
| `roles:read`, `roles:manage` | View roles; create, edit and delete custom roles |
| `role_bindings:manage` | View and change role assignments |
| `permissions:read` | View the permission catalog |
| `realms:read` | View tenants |
| `realms:create` | Create tenants |
| `realms:update` | Edit the selected tenant |
| `realms:delete` | Offboard and delete tenants, record host wipe attestations |
| `integrations:read` | View identity providers |
| `integrations:oidc:manage`, `integrations:ldap:manage`, `saml:manage` | Manage OIDC, LDAP and SAML providers |
| `scim:read`, `scim:manage` | View and manage SCIM clients, tokens and bindings |
| `api_keys:read`, `api_keys:create`, `api_keys:rotate`, `api_keys:revoke` | View, create, rotate and delete API keys |
| `service_accounts:read`, `service_accounts:create`, `service_accounts:update`, `service_accounts:disable`, `service_accounts:delete` | View, create, edit, disable and delete service accounts |
| `access_review:read`, `access_review:manage` | View access reviews; start campaigns |

## Infrastructure

| Permission | Allows |
| --- | --- |
| `nodes:read`, `nodes:manage` | View Nodes, Node Policies and Node groups; enroll, change, revoke and remove them |
| `policies:activate` | Publish Node Policies and run staged rollouts |
| `indexers:read`, `indexers:manage` | View Indexers; enroll, rename and decommission them |
| `indexers:enroll` | Create and revoke Indexer install and uninstall tokens |
| `indexers:configure` | Assign a policy to an Indexer |
| `indexers:drain` | Drain and resume Indexer ingestion |
| `indexers:identity:manage` | Revoke and rotate Indexer identities |
| `indexers:storage_key:rotate` | Rotate an Indexer storage key |
| `indexers:verify`, `indexers:restore` | Request integrity audits and restores |
| `indexer_policies:read`, `indexer_policies:manage`, `indexer_policies:activate`, `indexer_policies:assign` | View, edit, publish and assign Indexer Policies |
| `indexer_groups:read`, `indexer_groups:manage` | View and manage Indexer groups |
| `updates:read`, `updates:manage` | View **Software**; request updates, manage update policies and approvals |
| `releases:read`, `releases:manage` | View and publish installers |
| `control_plane:read`, `control_plane:manage` | View and change **Configuration** and **High Availability** |
| `llm:read`, `llm:manage` | View and manage **Smart LLM Pools** |

## Administration

| Permission | Allows |
| --- | --- |
| `settings:read`, `settings:update` | View settings; set scoped values and the default application |
| `settings:runtime:manage` | Save runtime settings |
| `settings:security:manage` | Save the tenant Security Policy |
| `settings:cross_realm` | Set scoped values for another tenant |
| `secrets:read`, `secrets:manage` | View, add, rotate and revoke secrets |
| `crypto:rotate` | Rotate the secret wrapping and attestation keys |
| `telemetry:read`, `telemetry:manage` | View and manage platform Telemetry routes |
| `integrations:catalog:read` | View the integrations **Marketplace** |
| `integrations:install`, `integrations:configure`, `integrations:disable`, `integrations:test`, `integrations:delete` | Add, edit, disable, test and remove integrations |
| `smtp:manage`, `integrations:smtp:manage` | Open **Email (SMTP)**; read and save the mail accounts |
| `licenses:read`, `licenses:manage` | View **Licensing**; import and revoke License documents at platform scope |
| `jobs:read`, `jobs:manage`, `jobs:cross_realm` | View, queue and cancel jobs; reach other tenants |
| `monitoring:read` | View Control Plane background workers |
| `packs:read`, `packs:manage` | View and manage content packs |
| `audit:read` | Read audit records |

## Notifications, approvals and Vela

| Permission | Allows |
| --- | --- |
| `notifications:read`, `notifications:manage` | List notifications; mark and dismiss them |
| `notifications:broadcast` | Send and retract broadcasts |
| `notifications:compose` | Upload notification images |
| `vela:use` | Ask Vela questions, and decide changes Vela staged for you |
| `vela:runs:read` | Read every Vela run in the tenant |

Each kind of approval request names its own permissions, one to see it and one to decide it. See [Request kinds](../approvals/decide-a-request.md#request-kinds).

## Built-in roles

| Role | What it is for | Risk |
| --- | --- | --- |
| **Platform administrator** | Every permission, platform-wide: every tenant, identity, licensing, deployment settings and every product. The only role held platform-wide. | Critical |
| **Realm administrator** | Every permission inside its own tenant: members and roles, sign-in settings, products and their configuration. Nothing platform-wide. | High |
| **Security engineer** | Builds and runs detection in its tenant: Detection Rules, Node Policies, Security Policies, Nodes, Indexers, Indexes, Data Views, integrations, packs, dashboards, saved searches and product settings. No identity, roles, licensing or tenant settings. | High |
| **Security analyst** | Investigates and responds in its tenant: search, alerts, cases, investigations and triage, with read access to intelligence, findings and dashboards. Changes no configuration. | Medium |

Earlier releases had more built-in roles. When the Control Plane starts, it moves every assignment of a retired role to the closest of the four, tenant by tenant: administrator roles to **Realm administrator**, engineering and configuration roles to **Security engineer**, and read-only and auditor roles to **Security analyst**. Only someone who was already a Platform administrator stays one. Invitations, identity provider defaults and group mappings, open access reviews and service accounts follow the same way, and the history keeps the old names. Custom roles are not changed.

Built-in roles cannot be edited. Clone one to make an editable copy. See [Create a custom role](../identity/create-a-role.md).

## Next steps

- [Realms and scopes](../concepts/realms-and-scopes.md)
- [Assign a role](../identity/assign-a-role.md)
- [Error messages and codes](error-codes.md)
