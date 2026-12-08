---
description: "Connect an LDAP or Active Directory directory so people sign in with their directory account, and keep accounts and groups in step by synchronization."
tags: [Platform, Identity, LDAP]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Connect an LDAP directory

An LDAP provider lets people sign in with their directory account under **Directory sign in** on the sign-in page. It can also read the directory's people and groups into the tenant, and keep them in step: when someone leaves the directory, their Console account follows.

| You want to | Read |
| --- | --- |
| See your directories | [Find your directories](#find-your-directories) |
| Connect a directory | [Add the provider](#add-the-provider) |
| Choose when accounts are read again | [Set synchronization](#set-synchronization) |
| Check the connection and run a synchronization | [Test and synchronize](#test-and-synchronize) |

## Before you begin

- A License that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).
- A directory account the Console can read the directory with, and its password stored in the Console. See [Store and rotate secrets](../administration/manage-secrets.md).
- For synchronization on a schedule, a service account to run it. See [Create a service account](create-a-service-account.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open **Identity Providers** | `integrations:read` |
| Add, change, test, synchronize or remove a directory | `integrations:ldap:manage` |

## Find your directories

<figure><picture><source srcset="../.gitbook/assets/platform-access-ldap-providers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-ldap-providers.webp" alt="The LDAP section of Identity Providers with search, Add LDAP provider, and each directory with its endpoint and status"></picture><figcaption><p>LDAP directories</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Identity Providers**, then **LDAP**.

1. **Search providers** finds a directory by name.
2. **Add LDAP provider** connects a new directory.
3. **Endpoint** is the directory server and port the Console connects to.
4. **Status** is **enabled** when people can sign in with the directory and it synchronizes.

**Archived**, next to **Providers**, lists removed directories with their synchronization history.

## Add the provider

<figure><picture><source srcset="../.gitbook/assets/platform-access-add-ldap-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-add-ldap.webp" alt="The Add LDAP provider sheet with provider name, directory type, host, port, encryption and the bind account"></picture><figcaption><p>Add an LDAP directory</p></figcaption></figure>

Select **Add LDAP provider**.

1. **Provider name** is the name people choose under **Directory** on the sign-in page.
2. **Directory type** is **Active Directory**, **OpenLDAP** or **Generic LDAP**. It sets sensible defaults for the fields below.
3. **Host** is the directory server.
4. **Port** is 636 by default, the usual port for an encrypted connection.
5. **Encryption** is **LDAPS**, **StartTLS** or **None**. Use **None** only on a test network.
6. **Bind DN** is the directory account the Console reads with. Choose its **Bind password** from the stored secrets.

Keep **Validate TLS certificates** on. Under **Search**, enter the **Base DN**, the part of the directory to read. Under **Sign-in and accounts**, **Allow directory sign-in** and **Create accounts on first sign-in** decide whether people can sign in and get an account the first time. **Require a mapped group** lets in only members of a group you map to a role under **Group roles**. Select **Create provider** at the bottom of the sheet.

## Set synchronization

<figure><picture><source srcset="../.gitbook/assets/platform-access-ldap-sync-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-ldap-sync.webp" alt="The Synchronization part of the LDAP provider sheet with how it runs, the interval, what happens when a user disappears and when identity data conflicts"></picture><figcaption><p>Synchronization settings</p></figcaption></figure>

Lower in the sheet, under **Synchronization**:

1. **Runs** is **At sign-in only**, **When someone starts it** or **On a schedule**.
2. **Every (seconds)** is the interval of a schedule, at least 60 seconds.
3. **When a user disappears** is what happens to the account of someone no longer in the directory: **Disable the user**, **Keep the user active**, **Remove roles** or **Mark as orphaned**.
4. **When identity data conflicts** is what happens when a directory email or username belongs to another account: **Skip conflicting records**, **Update managed fields** or **Require review**.

## Test and synchronize

Select the directory in the list. Its sheet shows the **Configuration** and **Health and activity** of the directory: the last connection test, the last successful bind and the latest synchronization.

1. Under **More actions**, select **Test connection**, then **Test bind**.
2. Select **Preview users** and **Preview groups** to see what the Console would read. The preview shows the first 50 entries.
3. Select **Preview synchronization** for a dry run that changes nothing.
4. Select **Apply sync**, then confirm with **Apply synchronization**.

The sheet follows the synchronization while it runs, then lists its results. Synchronization is not offered while the directory is disabled, or when it runs **At sign-in only**.

**Remove provider**, under **More actions**, stops directory sign-in and signs its people out. Their accounts, role assignments and synchronization history are kept.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The directory username or password is incorrect.** | At sign-in, the directory refused the person's account. | The person checks their directory password. |
| **The directory service account could not sign in. Ask an administrator to check the directory settings.** | The bind account or its password is wrong. | Check the **Bind DN** and the stored **Bind password**, then select **Test bind**. |
| **The directory returned no users although managed accounts exist.** | The search found nobody, often because of a wrong search base, filter or permission. Nothing was changed. | Check the **Base DN** and filters, then preview again. |
| **The directory email changed. An administrator must review the account's verified recovery or MFA address before sign-in or sync can continue.** | A person's email changed in the directory. | Review that person's email addresses. See [Manage a user account](manage-a-user.md). |
| **A directory email or username belongs to another account. Review the conflict; accounts are never linked automatically.** | Two accounts claim the same identity. | Review both accounts, then synchronize again. |

## Next steps

- [Create a group](create-a-group.md)
- [Provision users with SCIM](provision-with-scim.md)
- [Sign in to the Console](../account/sign-in.md)
