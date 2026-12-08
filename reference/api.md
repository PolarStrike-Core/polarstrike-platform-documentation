---
description: "Open the Control Plane API documentation from the Console, authenticate a script with an API key, and read the outcome and codes of each answer."
tags: [Platform, API, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# API reference

Every Console page works through the Control Plane API, and scripts and integrations can call the same API. Its full reference, every operation with its parameters and answers, is built into the Control Plane and opens from the Console.

## Open the API documentation

<figure><picture><source srcset="../.gitbook/assets/platform-ops-user-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-user-menu.webp" alt="The user menu open, with Account, Documentation, API documentation and Logout"></picture><figcaption><p>API documentation in the user menu</p></figcaption></figure>

Select your initials at the top right to open the user menu.

1. **Documentation**: opens this product documentation in a new tab.
2. **API documentation**: opens the interactive API reference of this Control Plane in a new tab. It lists every operation grouped by subject, with its parameters, the shape of its answer and its operation name, and lets you try a request with your session.

The reference always matches the Control Plane that serves it, so it shows exactly the operations of your version.

## Authenticate a script

| Caller | Credential |
| --- | --- |
| The Console | Your session, set when you sign in |
| A script or an integration | An API key, sent as a bearer token in the authorization header of every request |

An API key acts with the scopes chosen when it was created, in the tenant it belongs to. It never acts with more than its creator could do. See [Create an API key](../identity/create-an-api-key.md).

A request runs in one scope: one tenant, or the platform. An operation that needs a tenant refuses a request without one, and a platform operation refuses a request made in a tenant. See [Realms and scopes](../concepts/realms-and-scopes.md).

{% hint style="warning" %}
Treat an API key like a password. Keep it in your secret store, never in a script's source, and delete it as soon as it is no longer needed or may have leaked. See [Create an API key](../identity/create-an-api-key.md).
{% endhint %}

## Read an answer

Every answer has the same three parts:

| Part | Holds |
| --- | --- |
| Outcome | Success or error. |
| Data | What you asked for. It is empty when the request failed. |
| Codes | Machine-readable codes. A failure carries at least one; a success can carry advisory codes. A failure also carries a sentence that explains it. |

Branch on the codes, never on the response status: one status covers many different refusals. The codes are the ones listed in [Error messages and codes](error-codes.md), and the product spaces list their own. When the Control Plane answers "Too many requests", wait for the interval the answer names before you try again.

## Next steps

- [Create an API key](../identity/create-an-api-key.md)
- [Error messages and codes](error-codes.md)
- [Permissions](permissions.md)
