---
description: "Point the platform at your mail relay, verify it with a test message, and keep email-based sign-in and notifications working."
tags: [Platform, Administration, Email, SMTP]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Configure email delivery

The platform sends invitations, password reset links, email sign-in codes and email notifications through one SMTP relay. **Management** > **Email (SMTP)** configures it. These flows stay unavailable until the relay is configured and verified.

## Before you begin

- `integrations:smtp:manage` to see **Email (SMTP)** in the navigation, and `smtp:manage` to read and save the relay. See [Permissions](../reference/permissions.md).
- The relay password stored as a secret. The form accepts only a stored secret, not a raw password or a `vault:` or `kms:` reference. See [Store and rotate secrets](manage-secrets.md).
- An email address on your own account, for the test message. See [Manage your profile and preferences](../account/manage-your-profile.md).

## Configure the relay

1. Open **Management** > **Email (SMTP)**.
2. Turn on **Enabled**.
3. Under connection, enter **Host** and **Port** (587 for STARTTLS, 465 for TLS, 25 for plain), and choose **Encryption**: `starttls`, `tls` or `none`.
4. Enter **Username** and choose the **Password (secret reference)**.
5. Under sender, enter **From email**, **From name**, an optional **Reply-to email** and the **Timeout (seconds)**.
6. Select **Save configuration**. The Console shows **SMTP configuration saved.**

Saving clears the verified state. The status panel reads **Enabled, not verified**.

## Verify the relay

1. Under **Test & verify**, enter a **Test recipient**, or leave it blank to send to your own account email.
2. Select **Send test email** or **Verify connection**. Both send the same test message.

A delivered test marks the relay verified, and the status reads **Active**.

{% hint style="success" %}
After verification, **Forgot your password?** appears on the sign-in page and **Email code** becomes available as an MFA method.
{% endhint %}

## Disable the relay or clear its secret

Under **Sensitive actions**:

- **Disable** stops email delivery. Email-dependent sign-in and notification flows become unavailable.
- **Clear secret** removes the password reference. SMTP authentication fails until you choose another secret.

## Errors

| Code | Meaning | What to do |
| --- | --- | --- |
| `SMTP_TEST_002` | The relay refused the message. | Check the host, port, encryption, credentials and sender. |
| `SMTP_VERIFY_003` | Nothing is saved yet, or your account has no email address. | Save the configuration, or add an email to your profile. |
| `SMTP_CONFIG_002` | The secret reference is not valid. | Choose a stored secret. |
| `AUTH_MFA_004` | No enabled and verified sender exists for email codes. | Verify the relay. |

## Next steps

- [Set up multi-factor authentication](../account/set-up-mfa.md)
- [Add a user](../identity/add-a-user.md)
- [Set your notification preferences](../notifications/notification-preferences.md)
