---
description: "Connect an Active Directory or LDAP server for directory sign-in, preview its users and groups, and synchronize them."
tags: [Platform, Identity, LDAP, Directory]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Connect an LDAP directory

An LDAP provider lets users sign in with their directory account under **Directory sign in**, and imports directory users and groups into the realm by synchronization.

## Before you begin

- `integrations:read` to open **Identity Providers**, and `integrations:ldap:manage` to add or change a provider. See [Permissions](../reference/permissions.md).
- A license that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).
- The bind password stored as a Control Plane secret. See [Store and rotate secrets](../administration/manage-secrets.md).
- For scheduled synchronization, a service account to run it. See [Create a service account](create-a-service-account.md).

## Add the provider

1. Open **Management** > **Identity Providers** and select the **LDAP** tab.
2. Select **Add LDAP provider**.
3. Under **Directory**, enter **Provider name** and choose **Directory type**: **Active Directory**, **OpenLDAP** or **Generic LDAP**.
4. Under **Connection**, enter **Host** and **Port** (636 by default), choose **Encryption** (**LDAPS**, **StartTLS** or **None**), and enter **Bind DN** with its **Bind password reference**. Keep **Validate TLS certificates** on.
5. Under **Search**, enter **Base DN**. The default **User filter** is `(&(objectClass=user)(objectCategory=person))` and the default **Group filter** is `(objectClass=group)`.
6. Check the attribute mappings. For Active Directory the defaults map `username` to `sAMAccountName`, `email` to `mail` and `external_id` to `objectGUID`.
7. Under **Login and provisioning**, set **Login attribute**, **Allow directory sign-in** and **Create users on first sign-in**, and optionally a **Default role**.
8. Under **Synchronization**, choose the **Sync mode**: **Sign-in only**, **Manual** or **Scheduled**. A scheduled interval is at least 60 seconds.
9. Choose what happens **When a user disappears from the directory** and **When identity data conflicts**.
10. Save the provider.

## Test and preview

Select the provider row. In the detail sheet:

1. Select **Test connection**, then **Test bind**.
2. Select **Preview users** and **Preview groups**. The preview shows the first 50 entries.
3. Select **Preview synchronization** for a dry run.

## Synchronize

1. Select **Apply sync**.
2. Read **Apply directory synchronization** and select **Apply synchronization**.

The **Synchronization job** panel follows the run, and **Published synchronization results** lists warnings such as `LDAP_ACCOUNT_DISABLED` or `LDAP_GROUPS_ORPHANED`. Sync buttons are disabled while the provider is disabled or its mode is **Sign-in only**.

## Remove the provider

**Remove provider** stops directory sign-in and revokes sessions. Identity records, role assignments and synchronization history are retained. **View archived providers** lists removed providers and their history.

## Errors

| Code | Meaning |
| --- | --- |
| `LDAP_CONNECTION_001`, `LDAP_BIND_001` | The server could not be reached, or the bind failed. |
| `LDAP_FILTER_001`, `LDAP_SEARCH_001` | The filter is invalid, or the search failed. |
| `LDAP_PROVIDER_001` | A connection, type, mode, page size or behaviour value is invalid. |
| `LDAP_PROVIDER_CHANGED` | The provider changed since you opened it. Reload it. |
| `LDAP_SYNC_NOT_CONFIGURED` | Synchronization is not configured for this provider. |
| `LDAP_SYNC_EMPTY_DIRECTORY` | The directory returned no entries, so nothing was applied. |
| `CONFLICT` "A synchronization is already pending for this provider." | Review the pending job before starting another. |

## Next steps

- [Create a group](create-a-group.md)
- [Provision users with SCIM](provision-with-scim.md)
- [Sign in to the Console](../account/sign-in.md)
