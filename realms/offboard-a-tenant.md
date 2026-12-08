---
description: "Offboard a tenant to block every sign-in, then delete it to purge its data with a receipt for each part and product."
tags: [Platform, Realms, Deletion]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Offboard and delete a tenant

Retiring a tenant takes two steps. Offboarding archives the tenant and stops everyone in it from signing in. Deleting then purges its data from every part and product that holds it, and gives you a receipt for each. Both steps happen in **Platform administration**.

## Before you begin

- A platform role that may delete tenants, for example **Super Admin**. See [Realms and scopes](../concepts/realms-and-scopes.md).
- **Platform administration** chosen in the scope menu. Inside a tenant, these actions are not offered. See [Switch realm or platform scope](switch-scope.md).
- A second sign-in factor on your account, in case the deployment asks you to confirm it is you. See [Set up multi-factor authentication](../account/set-up-mfa.md).

{% hint style="warning" %}
Offboarding cannot be undone. When each tenant has its own encryption key for secrets, offboarding destroys that key, and the secrets sealed under it cannot be recovered. Deletion cannot be undone either.
{% endhint %}

## Offboard the tenant

<figure><picture><source srcset="../.gitbook/assets/platform-access-tenant-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-tenant-actions.webp" alt="A tenant sheet with its overview and the More actions menu open on Offboard tenant"></picture><figcaption><p>Offboard a tenant</p></figcaption></figure>

On the **Tenants** page, select the tenant to open its sheet, then select **More actions**.

1. **Overview** shows the tenant's name, slug, status and attributes. Check that it is the tenant you mean.
2. **Offboard tenant** opens a confirmation that names the tenant. Read what offboarding does, then select **Offboard tenant**.

The sheet then shows **Offboarding**: whether the tenant was **Archived**, whether its **Key destroyed**, and whether a **Purge required**. The tenant's data stays until you delete the tenant.

## Delete the tenant

<figure><picture><source srcset="../.gitbook/assets/platform-access-tenant-delete-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-tenant-delete.webp" alt="The sheet of an offboarded tenant with the notice that its data is retained until deletion, and the Delete tenant button"></picture><figcaption><p>Delete an offboarded tenant</p></figcaption></figure>

1. **Tenant offboarded** says that the tenant's data is kept until you delete the tenant, and what deleting does.
2. **Delete tenant** opens a confirmation that names the tenant. Type the tenant's name to confirm, then select **Delete tenant**.

Deletion purges the tenant's data and issues a receipt for each part and product. Audit records, the deletion receipts and the archived tenant record they refer to are kept. An active legal hold or a retention window that has not ended refuses the deletion before anything is removed.

## Read the result

| The sheet shows | Meaning | What to do |
| --- | --- | --- |
| **Complete** | Every part purged its data. Each receipt shows what was removed. | Nothing. |
| **Outstanding** | Purges are still running. | Select **Check again** later. |
| **Incomplete** | Some items failed. | Select **Resume deletion**. It skips what is already deleted and retries the rest. |
| A refusal that lists blockers | A legal hold or a retention window stopped the deletion. Nothing was removed. | Resolve the blockers, then delete again. |

## Attest that a host was wiped

A tenant's Nodes and Indexers keep data on their own hosts. The receipt lists each host and whether it erased its data. When a host could not erase itself, wipe it yourself and record that you did:

1. Next to the host, select **Attest wiped**. The sheet **Attest Node host wiped** or **Attest Indexer host wiped** opens.
2. Choose how the host was wiped, for example **Disks securely erased** or **Host reimaged or reinstalled**.
3. Enter when it was wiped, and the reason and where the evidence is kept.
4. Confirm that the record is accurate, then select **Record attestation**.

The deletion runs again and the host shows as **Attested**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This page belongs to Platform administration** | You opened **Tenants** from inside a tenant. | Choose **Platform administration** in the scope menu. |
| **Delete tenant** is greyed out | The tenant list could not reload, or another step must come first. Point at the button to read why. | Reload the page, then try again. |
| **Verify your identity** | The deployment asks for a fresh proof before a deletion. | Confirm with your passkey or authenticator app, then delete again. |

## Next steps

- [Realms and scopes](../concepts/realms-and-scopes.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
- [Manage a Node](../infrastructure/manage-a-node.md)
