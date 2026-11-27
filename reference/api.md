---
description: "Find the Control Plane API reference, authenticate a request with a session or an API key, and read the response envelope."
tags: [Platform, API, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# API reference

Every Console page works through the Control Plane API. You can call the same API from scripts and integrations.

## Where the API lives

| Path on the Control Plane origin | Serves |
| --- | --- |
| `/api/v1/...` | The API |
| `/api/docs` | The API reference, an interactive Swagger UI |
| `/openapi.json` | The OpenAPI document the reference reads |

Open the reference from the user menu with **API documentation**, or open [/api/docs](/api/docs) directly. Every operation lists its path, its parameters, its response schema and its operation ID, grouped by tag.

## Authenticate

| Caller | Credential |
| --- | --- |
| The Console | The session cookie set at sign-in |
| A script or integration | An API key in the `Authorization` header as a bearer credential |

{% code title="Request with an API key" %}
```http
GET /api/v1/auth/me/realms
Authorization: Bearer <API key secret>
```
{% endcode %}

An API key acts with the scopes chosen when it was created, in the realm it belongs to. See [Create an API key](../identity/create-an-api-key.md).

A request runs in one scope: a realm or the platform. A route that needs a realm refuses a request without one with `REQUEST_REALM_REQUIRED`, and a platform route refuses a realm-scoped request with `PLATFORM_SCOPE_REQUIRED`. See [Realms and scopes](../concepts/realms-and-scopes.md).

## Read the response envelope

Every response has the same envelope:

| Field | Holds |
| --- | --- |
| `code` | `SUCCESS` or `ERROR` |
| `data` | The payload on success, `null` on failure |
| `codes` | Machine-readable codes. A failure carries at least one. A success can carry advisory codes. |
| `message` | Human-readable detail of a failure, when the Control Plane provides one |

{% code title="A refused request" %}
```json
{
  "code": "ERROR",
  "data": null,
  "codes": ["REALM_SLUG_TAKEN"],
  "message": "Another realm already uses this slug. Choose a different slug."
}
```
{% endcode %}

Branch on the codes, not on the HTTP status: one status covers many conditions. A `RATE_LIMITED` response carries a `Retry-After` header. See [Error messages and codes](error-codes.md).

## Related

- [Create an API key](../identity/create-an-api-key.md)
- [Error messages and codes](error-codes.md)
- [Permissions](permissions.md)
