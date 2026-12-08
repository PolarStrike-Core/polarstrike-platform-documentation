---
description: "Change the configuration of the Control Plane in Platform administration, and the runtime settings, Telemetry routes and Vela limits of a tenant in Tenant settings."
tags: [Platform, Administration, Configuration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Change Control Plane configuration

**Platform settings**, **Configuration** opens one of two pages, depending on the scope you work in. In Platform administration it shows the configuration of the Control Plane itself. In a tenant it shows **Tenant settings**: how that tenant runs and how its people sign in. Each section is saved on its own.

| You want to | Read |
| --- | --- |
| Change how the Control Plane runs | [Change the Control Plane configuration](#change-the-control-plane-configuration) |
| Change logging and retention for a tenant | [Change a tenant's settings](#change-a-tenants-settings) |
| Send a tenant's records somewhere | [Route a tenant's Telemetry](#route-a-tenants-telemetry) |
| Choose where people land after sign-in | [Choose the default application](#choose-the-default-application) |

## Change the Control Plane configuration

<figure><picture><source srcset="../.gitbook/assets/platform-ops-cp-configuration-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-cp-configuration.webp" alt="The Control Plane configuration page with what is in effect, how many settings differ from the default, the Save changes bar and the configuration sections"></picture><figcaption><p>Control Plane configuration</p></figcaption></figure>

Switch to Platform administration and open **Configuration**. See [Realms and scopes](../concepts/realms-and-scopes.md). The header shows the **Control Plane** that answered, the **Saved configuration**, and **In effect** once every instance applied it.

1. **Changed from default**: how many settings differ from their default.
2. **Save changes**: saves what you changed in every section. **Discard changes** beside it drops your edits.
3. **Network and web**: one of the sections, listed below.

| Section | What it holds |
| --- | --- |
| **Network and web** | Where the Control Plane answers, who may call it, and the Console it serves. |
| **Identity and access** | Sessions, sign-in limits, passkeys, single sign-on and API keys of the whole deployment. |
| **Data and trust** | The Control Plane's own event store and Telemetry spool, certificate lifetimes, and how tenants' secrets are sealed. |
| **Observability and runtime** | Deployment, logging, self-monitoring and the process itself. |
| **Telemetry routes**, **Telemetry spool** | Where the Control Plane's own records go, and what waits until a destination confirms them. |
| **Vela models**, **Vela limits** | The model pool Vela uses, and the question limits a tenant gets without its own. |
| **Software updates** | How the last look for new releases went. |
| **Default application** | Where a person lands after sign-in, and whose artwork the sign-in page shows. |

To change a setting:

1. Edit it in its section. A changed field shows **Changed from its default**, and **Use the default again** brings the default back.
2. Select **Save changes**. **Review configuration changes** opens, with the **Currently effective** and the **Previously saved** value of each change, and whether it **Applies at once**.
3. Select **Save reviewed changes**.

Saved changes apply while the Control Plane runs. Each instance reports when it applied them; until then the page reads **Not fully applied yet**. A secret field shows only where the secret comes from, never the secret.

## Change a tenant's settings

<figure><picture><source srcset="../.gitbook/assets/platform-ops-tenant-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-tenant-settings.webp" alt="The Tenant settings page with its sections for runtime settings, the Security Policy, Telemetry routes and spool and Vela, and the log level and retention of the tenant"></picture><figcaption><p>Tenant settings</p></figcaption></figure>

In a tenant, open **Configuration**. The page reads **Tenant settings**.

1. **Runtime settings**: the tenant's logging, request time limit and retention. They apply at once.
2. **Security policy**: how people sign in to the tenant. See [Set the tenant Security Policy](set-the-security-policy.md).
3. **Telemetry routes**: where the tenant's records from the Control Plane go. See [Route a tenant's Telemetry](#route-a-tenants-telemetry). **Telemetry spool**, below it, shows what waits until its destination confirms it.
4. **Log level**: how much the tenant logs. **Request timeout** sets how many seconds a request may take, **Event retention** and **Audit retention** how many days events and the audit log are kept.

**Vela models** chooses the model pool Vela uses in the tenant, and **Vela limits** its question limits. A tenant without its own Vela limits uses the platform's. Save each section with the **Save changes** bar that appears when you edit it.

## Route a tenant's Telemetry

Under **Telemetry routes**, add a route and choose where the records go: the tenant's Indexers, a syslog destination such as an external SIEM, or a file on the Control Plane host. A route can keep only records from a minimum severity, or from one Index. For syslog over TLS, keep the server certificate check on.

## Choose the default application

In Platform administration, under **Default application**, choose the product people land in after they sign in. **Automatic** keeps working when the License changes, and only licensed products are offered. When nothing is licensed, signing in opens Management.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open the Control Plane configuration | `control_plane:read` |
| Save the Control Plane configuration | `control_plane:manage` |
| Open Tenant settings | `settings:read` |
| Save runtime settings | `settings:runtime:manage` |
| Change Telemetry routes | `telemetry:manage` |
| Change the default application | `settings:update` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Configuration changed. Review the latest settings before saving." | Someone saved a newer configuration while you edited. | Select **Discard changes**, then make your change again. |
| "A section cannot be saved as it is. It says why." | A value in one section is not valid. | Open the section, correct the marked field, then save. |
| "The saved configuration is invalid, so this Control Plane keeps running on its last valid one." | A saved value cannot be used. | Correct the setting the page marks, or bring back its default. |
| "Configuration save outcome awaiting confirmation." | The Console did not hear back from the Control Plane. | Select **Check saved result** before you change anything else. |
| "Changing this requires the control_plane:manage permission." | You can read the configuration but not change it. | Ask a platform administrator. |

## Next steps

- [Set the tenant Security Policy](set-the-security-policy.md)
- [Override a setting with Scoped Settings](scoped-settings.md)
- [Add a Control Plane replica](../infrastructure/add-a-replica.md)
