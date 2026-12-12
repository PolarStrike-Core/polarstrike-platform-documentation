---
description: "Find the people of a tenant, create a local or single sign-on user, invite one to choose their own password, and make a platform administrator."
tags: [Platform, Identity, Users]
publishedAt: "2026-11-20"
updatedAt: "2026-12-08"
---

# Add a user

**Users**, under **Identity & Access** in the navigation menu, lists the people of the current tenant: how they sign in, their status and their last sign-in. You add a person there. People also arrive on their own: the first time they sign in with single sign-on or a directory account, from a directory synchronization, or from SCIM provisioning.

| You want to | Read |
| --- | --- |
| Find a person | [Find a user](#find-a-user) |
| Create a person's account | [Create the user](#create-the-user) |
| Choose how they sign in and what they get | [Set sign-in and access](#set-sign-in-and-access) |
| Let them choose their own password | [Invite instead of setting a password](#invite-instead-of-setting-a-password) |
| Give someone the whole deployment | [Make a platform administrator](#make-a-platform-administrator) |

## Before you begin

- The tenant the person belongs to, chosen in the scope menu. See [Switch realm or platform scope](../realms/switch-scope.md).
- For an invitation, working email delivery. See [Configure email delivery](../administration/configure-smtp.md).
- For a single sign-on user, an OIDC provider. See [Configure OIDC single sign-on](configure-oidc.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open **Users** | `users:read` |
| Create a user | `users:create` |
| Make a platform administrator | `role_bindings:manage`, in Platform administration |

## Find a user

<figure><picture><source srcset="../.gitbook/assets/platform-access-users-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-users.webp" alt="The Users list with search, Add user, and each person with email, username, status, sign-in source and last login"></picture><figcaption><p>Users</p></figcaption></figure>

1. **Search users** finds a person by name, username, email or sign-in source.
2. **Add user** creates a person's account.
3. **password reset** marks a person who must choose a new password at the next sign-in.
4. **locked** marks a person locked out after too many failed sign-ins. The lock ends by itself, or an administrator clears it.

**Source** says how the person signs in: **local** with a Console password, or through **oidc**, **saml**, **ldap** or **scim**. **Last login** shows **Never** for someone who has not signed in yet. Select a row to open the person. See [Manage a user account](manage-a-user.md).

## Create the user

<figure><picture><source srcset="../.gitbook/assets/platform-access-create-user-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-create-user.webp" alt="The Create user sheet with the email, username and display name filled in, and the Create user button"></picture><figcaption><p>Create a user</p></figcaption></figure>

Select **Add user**. **Create user** opens.

1. **Email** is the person's email address. It receives invitations and password reset links.
2. **Username** is the name they type to sign in. It must be unique in the tenant.
3. **Display name** is how they appear to others. **First name**, **Last name** and **Avatar URL** are optional too.
4. **Create user** creates the account. The person appears in the list.

## Set sign-in and access

<figure><picture><source srcset="../.gitbook/assets/platform-access-create-user-access-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-create-user-access.webp" alt="The lower part of the Create user sheet with the authentication choice, the initial password, the initial status and the groups and roles to give"></picture><figcaption><p>Sign-in and access for a new user</p></figcaption></figure>

Lower in **Create user**:

1. **Authentication** is **Local password** for a Console password, or **OIDC / SSO** for a person who signs in through your identity provider. An OIDC user has no Console password.
2. **Initial password** is the first password of a local user. Tell it to the person by a safe channel.
3. **Require password change on first login** makes them replace it the first time they sign in. It is ticked by default.
4. **Initial status** is **Active**, **Invited** for a local user, or **Disabled** to create the account without letting it sign in yet.
5. **Groups** makes the person a member of local groups, and **Direct roles** gives roles straight away. Both are optional. See [Create a group](create-a-group.md).

{% hint style="info" %}
Directory users are not created here. They come from the directory itself. See [Connect an LDAP directory](connect-ldap.md).
{% endhint %}

## Invite instead of setting a password

Choose **Local password**, then set **Initial status** to **Invited**. No password is set in the form. Instead the Console emails the person a link to choose their first password.

## Make a platform administrator

<figure><picture><source srcset="../.gitbook/assets/platform-access-platform-admin-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-platform-admin.webp" alt="The Add a platform administrator sheet in Platform administration with the person to choose, the Platform administrator role, and Add"></picture><figcaption><p>Add a platform administrator</p></figcaption></figure>

In Platform administration, **Users** lists the people of every tenant, with their **Tenant** and **Platform role**. Select **Add platform administrator**.

1. **Person** is the active person to promote, shown with their tenant.
2. **Platform role** shows the role the person receives, **Platform administrator**, with a short summary. It is the only role held platform-wide; every other role is given inside a tenant.
3. **Add** gives the role. The person now administers the deployment and governs every tenant, and keeps their account and roles in their own tenant.

To take the role away, select the person in the list, then **Remove** next to the platform role, and confirm with **Remove**. The deployment always keeps one Platform administrator.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Email and username are required.** | One of the two fields is empty. | Fill in both. |
| **That password was used recently or appears in a known breach corpus. Choose a different one.** | The initial password is a known leaked password. | Choose a different password. |
| **You cannot grant roles or permissions you do not hold yourself.** | A role you ticked grants a permission you do not have. | Untick that role, or ask someone who holds it. |
| **The user was created, but invitation delivery could not be confirmed.** | The account exists, but the invitation email may not have gone out. | Do not create the account again. The person can use **Forgot your password?** on the sign-in page. |
| **Add user** is greyed out | You lack the permission to create users. Point at the button to read why. | Ask an administrator. |

## Next steps

- [Manage a user account](manage-a-user.md)
- [Assign a role](assign-a-role.md)
- [Create a group](create-a-group.md)
