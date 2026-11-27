---
description: "Look up the platform permissions that gate each Console area, the actions they allow, and the built-in roles."
tags: [Platform, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Permissions

A permission names one action on one resource, written `resource:action`. This page lists the platform permissions by Console area. **Management** > **Permissions** shows the complete catalog of your deployment, including product permissions, with the API routes each one governs. Product permissions are listed in each product's space.

## Identity and access

| Permission | Allows |
| --- | --- |
| `users:read` | View users and the Access overview |
| `users:create` | Create users, reset passwords and MFA, clear lockouts, force a password change, revoke all sessions |
| `users:update` | Edit users and their group memberships |
| `users:disable` | Disable users |
| `users:delete` | Delete users, revoke a single session |
| `groups:read`, `groups:manage` | View groups; create, delete and change their members and roles |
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
| `service_accounts:read`, `:create`, `:update`, `:disable`, `:delete` | Manage service accounts |
| `access_review:read`, `access_review:manage` | View access reviews; start campaigns |

## Infrastructure

| Permission | Allows |
| --- | --- |
| `nodes:read`, `nodes:manage` | View Nodes, Node Policies and Node groups; enroll, change, revoke and remove them |
| `policies:activate` | Publish Node Policies and run staged rollouts |
| `indexers:read`, `indexers:manage` | View Indexers; enroll, rename and decommission them |
| `indexers:enroll` | Indexer enrollment and uninstall token routes |
| `indexers:configure` | Assign a policy to an Indexer |
| `indexers:drain` | Drain and resume Indexer ingestion |
| `indexers:identity:manage` | Revoke and rotate Indexer identities |
| `indexers:storage_key:rotate` | Rotate an Indexer storage key |
| `indexers:verify`, `indexers:restore` | Request integrity audits and restores |
| `indexer_policies:read`, `:manage`, `:activate`, `:assign` | Manage Indexer Policies |
| `indexer_groups:read`, `indexer_groups:manage` | Manage Indexer groups |
| `updates:read`, `updates:manage` | View Software; request updates, manage update policies and approvals |
| `releases:read`, `releases:manage` | View and publish installer artifacts |
| `control_plane:read`, `control_plane:manage` | View and change configuration and High Availability |
| `llm:read`, `llm:manage` | View and manage Smart LLM Pools |

## Administration

| Permission | Allows |
| --- | --- |
| `settings:read`, `settings:update` | View settings; set scoped values and the default application |
| `settings:runtime:manage` | Save runtime settings |
| `settings:security:manage` | Save the tenant Security Policy |
| `settings:cross_realm` | Set scoped values for another tenant |
| `secrets:read`, `secrets:manage` | View, add, rotate and revoke secrets |
| `crypto:rotate` | Rotate the secret wrapping and attestation keys |
| `telemetry:read`, `telemetry:manage` | View and manage platform telemetry routes |
| `integrations:catalog:read` | View the integrations Catalog |
| `integrations:install`, `:configure`, `:disable`, `:test`, `:delete` | Add, edit, disable, test and remove integrations |
| `integrations:smtp:manage`, `smtp:manage` | See **Email (SMTP)**; read and save the relay |
| `licenses:read`, `licenses:manage` | View licensing; import and revoke license documents at platform scope |
| `jobs:read`, `jobs:manage`, `jobs:cross_realm` | View, queue and cancel jobs; reach other realms |
| `monitoring:read` | View Control Plane background workers |
| `audit:read` | Read audit records |

## Notifications and Vela

| Permission | Allows |
| --- | --- |
| `notifications:read`, `notifications:manage` | List notifications; mark them and dismiss them |
| `notifications:broadcast` | Send and retract broadcasts |
| `notifications:compose` | Upload notification images |
| `vela:use` | Ask Vela questions |
| `vela:runs:read` | Read every Vela run in the realm |

## Built-in roles

| Role | Description in the catalog | Risk |
| --- | --- | --- |
| `super_admin` | Full, unrestricted access to every resource in the platform | critical |
| `platform_operator` | Manage realm registry, licensing, releases, and control-plane federation | critical |
| `realm_owner` | Manage everything inside one realm except platform registry, license minting, releases, and federation | high |
| `iam_admin` | Manage users, groups, roles, API keys, and service accounts inside one realm | high |
| `security_admin` | Author detection rules, security policies, and data views; triage alerts | high |
| `node_operator` | Manage realm nodes, indexers, updates, and enrollment | high |
| `integration_admin` | Manage integrations, identity providers, SMTP, connected apps, and notifications | high |
| `product_admin` | Manage realm settings, secrets, updates, jobs, and monitoring | high |
| `security_analyst` | Investigate and triage security events, alerts, and dashboards | medium |
| `auditor` | Read-only visibility across the platform, including audit records | low |

Built-in roles cannot be edited. Clone one to make an editable copy. See [Create a custom role](../identity/create-a-role.md).

## Related

- [Realms and scopes](../concepts/realms-and-scopes.md)
- [Assign a role](../identity/assign-a-role.md)
- [Error messages and codes](error-codes.md)
