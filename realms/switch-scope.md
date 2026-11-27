---
description: "Switch the Console between your sign-in realm, another realm where you hold a role, and the platform scope."
tags: [Platform, Realms]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Switch realm or platform scope

The scope selector in the top bar decides which realm the Console works in, or whether it works at platform scope. Its label shows the realm name, **Tenant** followed by the first characters of the realm ID, or **Platform**.

## Before you begin

- A live role binding in the realm you want to open, or platform roles for **Platform**. See [Realms and scopes](../concepts/realms-and-scopes.md).

## Switch scope

Switching closes current searches and reloads the page. Save open work first.

1. In the top bar, select the scope selector. Its accessible name is **Switch scope, current {label}**.
2. In **Select scope**, find the scope with **Find a tenant or platform**.
3. Under **Available scopes**, choose **Sign-in scope**, **Platform**, or a realm. A check mark labelled **Current scope** marks where you are. An inactive realm is disabled and shows its status.

The Console shows **Switching scope…** and reloads the page in the new scope. The choice applies to the current browser tab only.

{% hint style="info" %}
While another change is running, the selector shows "Wait for the current operation to finish before switching."
{% endhint %}

## If the scope is unavailable

| Screen | Meaning | What to do |
| --- | --- | --- |
| **Selected scope unavailable** with "Access to this scope could not be confirmed." | Your access to the scope could not be checked. | Select **Return to sign-in scope**, or retry. |
| **Selected scope unavailable** with "This scope requires multi-factor authentication." | The realm requires MFA and your account has no factor. | Select **Set up MFA**, add a method, then select the scope again. See [Set up multi-factor authentication](../account/set-up-mfa.md). |
| "Your account or realm changed. Reopen this screen." | You switched scope while a form was open. | Reopen the form in the new scope. |

## Next steps

- [Create a tenant](create-a-tenant.md)
- [Realms and scopes](../concepts/realms-and-scopes.md)
- [Assign a role](../identity/assign-a-role.md)
