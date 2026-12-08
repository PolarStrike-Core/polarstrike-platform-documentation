---
description: "Switch the Console between the tenants where you hold a role, Platform administration and the Platform space."
tags: [Platform, Realms]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Switch realm or platform scope

The scope menu at the top right decides which tenant the Console works in, or whether it works in **Platform administration**. Its label shows where you are now.

## Before you begin

- A role in the tenant you want to open, or a platform role for **Platform administration**. See [Realms and scopes](../concepts/realms-and-scopes.md).
- Save open work. Switching closes current searches and reloads the page.

## Switch scope

<figure><picture><source srcset="../.gitbook/assets/platform-access-scope-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-scope-menu.webp" alt="The scope menu open with a search box, Platform administration and Platform space under Administration, and the tenants under Tenants with the current one checked"></picture><figcaption><p>The scope menu</p></figcaption></figure>

Select the scope button in the top bar, here **Default Realm**, to open the menu.

1. **Find a tenant or platform** narrows a long list. Type part of a tenant's name.
2. **Platform administration** opens the Management home of the deployment, where you manage tenants, the License, email delivery and software.
3. **Platform space** opens Atlas on the Control Plane's own Telemetry.
4. **Tenants** lists every tenant where you hold a role. Select one to open its default product. A suspended or archived tenant cannot be selected and shows its status.
5. **The check mark** marks the scope you are in now.

The menu shows **Switching scope…**, then the Console reloads in the new scope. The choice applies to this browser tab only: other tabs keep their own scope.

{% hint style="info" %}
While a change you started is still being saved, the menu says **Wait for the current operation to finish before switching.**
{% endhint %}

## Go back to a tenant

<figure><picture><source srcset="../.gitbook/assets/platform-access-scope-menu-platform-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-scope-menu-platform.webp" alt="The scope menu opened in Platform administration, with Platform administration checked, the tenants below it and Use sign-in default at the bottom"></picture><figcaption><p>Back from Platform administration</p></figcaption></figure>

In Platform administration the scope button reads **Platform administration**, and products are not offered. To work in a product again, open the scope menu.

1. **Platform administration** carries the check mark while you are there.
2. **A tenant**, here **Default Realm**, takes you back into that tenant.
3. **Use sign-in default** clears this tab's choice and returns it to the destination your account opens by default.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Selected scope unavailable** with **Access to this scope could not be confirmed.** | The Console could not confirm your access, for example because your role there was removed. | Select **Return to sign-in scope**, or retry the check. |
| **Selected scope unavailable** with **This scope requires multi-factor authentication.** | The tenant requires a second sign-in factor and your account has none. | Select **Set up MFA**, add a method, then select the scope again. See [Set up multi-factor authentication](../account/set-up-mfa.md). |
| **Selected scope unavailable** with **This scope requires a passkey.** | The tenant requires a passkey. | Select **Add a passkey**, add one, then select the scope again. |
| **This page belongs to Platform administration** | You opened a deployment page from inside a tenant. | Choose **Platform administration** in the scope menu. |

## Next steps

- [Create a tenant](create-a-tenant.md)
- [Realms and scopes](../concepts/realms-and-scopes.md)
- [Assign a role](../identity/assign-a-role.md)
