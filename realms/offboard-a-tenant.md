---
description: "Offboard a tenant to block every sign-in, then delete it to purge its data with a receipt for each part and product."
tags: [Platform, Realms, Deletion]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Offboard and delete a tenant

Retiring a tenant takes two steps. Offboarding archives it and blocks every person in it from signing in. Deleting then purges its data from every part and product that holds it. Both steps are platform administration.

## Before you begin

- `realms:delete`. See [Permissions](../reference/permissions.md).
- The **Platform** scope. Inside a tenant the buttons are disabled with "Deleting a tenant is platform administration. Switch to the platform scope to offboard or delete it." See [Switch realm or platform scope](switch-scope.md).
- No child tenants under the tenant. Delete them first. See [Realms and scopes](../concepts/realms-and-scopes.md).
- An enrolled MFA method, when step-up is enabled on the deployment. See [Set up multi-factor authentication](../account/set-up-mfa.md).

{% hint style="warning" %}
Offboarding cannot be undone. When per-tenant secret encryption is on, the tenant's key is destroyed and the secrets sealed under it become unrecoverable. Deletion cannot be undone either.
{% endhint %}

## Offboard the tenant

1. Open **Management** > **Tenants** at platform scope.
2. Select the tenant row, then **Offboard tenant**.
3. Read **Offboard {name}?** and select **Offboard tenant**.

The **Offboarding** result shows whether the tenant was archived, whether its key was destroyed, and whether a purge is required. The tenant's data stays until you delete it.

## Delete the tenant

1. Select the archived tenant row, then **Delete tenant**.
2. In **Delete {name}?**, type the tenant name in **Type {name} to confirm**.
3. Select **Delete tenant**.

Deletion purges the tenant's data and issues a receipt for each part and product. Audit records, the deletion receipts and the archived tenant record they refer to are kept.

## Read the result

| Result | Meaning | What to do |
| --- | --- | --- |
| **Tenant data deleted** | Every part purged its data. The receipt shows the records removed and an **Evidence digest (SHA-256)**. | None. |
| **Deletion outstanding** | Purges are still running. | Select **Check again**. |
| **Deletion is incomplete** (`REALM_PURGE_INCOMPLETE`) | Some items failed. | Select **Resume deletion**. |
| **Deletion refused** (`REALM_PURGE_REFUSED`) | A legal hold or an unexpired retention window stopped the deletion. Nothing was removed. | Resolve the listed blockers, then delete again. |
| **Offboard the tenant first** (`REALM_NOT_OFFBOARDED`) | The tenant is not archived. | Offboard it first. |
| **Delete its child tenants first** (`REALM_HAS_CHILDREN`) | The tenant has child tenants. | Delete the children first. |
| **Verify your identity to delete** (`STEP_UP_REQUIRED`) | A fresh identity check is required. | Select **Verify identity**, then delete again. |

## Attest a wiped host

A tenant's Nodes and Indexers keep data on their own hosts. The deletion receipt lists each host with its state: **Erased**, **Attested**, **Never enrolled**, **Awaiting answer**, **Failed** or **Unreachable**. After you wipe a host that could not erase itself, record it:

1. Select **Attest wiped** next to the host. The sheet **Attest Node host wiped** or **Attest Indexer host wiped** opens.
2. Choose **How the host was wiped**, for example **Disks securely erased** or **Host reimaged or reinstalled**.
3. Enter **When it was wiped (your local time)** and **Reason and where the evidence is kept**.
4. Tick "I confirm this host's storage was wiped as described and that this record is accurate."
5. Select **Record attestation**.

## Next steps

- [Realms and scopes](../concepts/realms-and-scopes.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
- [Manage a Node](../infrastructure/manage-a-node.md)
