---
description: "Create a local or single sign-on user in the current realm, or invite one to choose their own password, and give initial access."
tags: [Platform, Identity, Users]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Add a user

**Management** > **Users** lists the Console users of the current realm with their status, authentication source and last sign-in. You add a user there. Users can also arrive from an identity provider: on first sign-in through OIDC or LDAP, from LDAP synchronization, or from SCIM provisioning.

## Before you begin

- `users:read` to open **Users**, and `users:create` to create a user. See [Permissions](../reference/permissions.md).
- The realm the user belongs to, selected in the scope selector. See [Switch realm or platform scope](../realms/switch-scope.md).
- For an invitation, a verified SMTP relay. See [Configure email delivery](../administration/configure-smtp.md).
- For a single sign-on user, an OIDC provider. See [Configure OIDC single sign-on](configure-oidc.md).

## Create the user

1. Open **Management** > **Users** and select **Add user**.
2. Under **Identity**, enter **Email** and **Username**. **First name**, **Last name**, **Display name** and **Avatar URL** are optional.
3. Under **Authentication**, choose **Local password** or **OIDC / SSO**.
4. Choose the **Initial status**: **Active**, **Invited** (local users only) or **Disabled**.
5. For an active local user, enter **Initial password**. **Require password change on first login** is ticked by default.
6. Optional: under **Access**, tick local **Groups** and **Direct roles**.
7. Select **Create user**.

The user appears in the list. Selecting the row opens the user's detail page.

## Invite instead of setting a password

Choose **Local password** and set **Initial status** to **Invited**. The Control Plane emails the user a link, valid for 24 hours, to choose their first password. No password is set in the form.

{% hint style="info" %}
LDAP users are not created here. Import them from the LDAP integration. See [Connect an LDAP directory](connect-ldap.md).
{% endhint %}

## Errors

| Code | Meaning | What to do |
| --- | --- | --- |
| `ALREADY_EXISTS` | Another user has this username or email. | Choose another value. |
| `SMTP_CONFIG_001` | You chose **Invited** and no mail transport is configured. | Configure SMTP, or set a password. |
| `USER_CREATED_INVITATION_DELIVERY_FAILED` | The user was created but the invitation email failed. | Close the form and review the user before requesting another link. |
| `AUTH_PASSWORD_001` | A local user needs a password or an invitation. | Enter **Initial password** or choose **Invited**. |
| `PRIVILEGE_ESCALATION_DENIED` | A selected role grants a permission you do not hold. | Remove the role, or ask a holder to grant it. |
| `LICENSE_CAPACITY_EXHAUSTED` | A licensed capacity is exhausted. | Review the **Capacity** tab in **Management** > **Licensing**. |
| `VALIDATION_001` | For example "password appears in a known breach corpus; choose a different one". | Correct the field the message names. |

## Next steps

- [Manage a user account](manage-a-user.md)
- [Assign a role](assign-a-role.md)
- [Create a group](create-a-group.md)
