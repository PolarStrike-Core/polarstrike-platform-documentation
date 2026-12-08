---
description: "Add the mail accounts the platform sends email through, choose which emails each one sends, and verify each account with a test message."
tags: [Platform, Administration, Email]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Configure email delivery

The platform sends invitations, activation links, password resets, sign-in codes, reports and notifications by email. **Administration**, **Email (SMTP)** holds the mail accounts it sends them through, and which emails each account sends. An email is only sent through an account that is enabled and verified.

| You want to | Read |
| --- | --- |
| See every mail account and what it sends | [Find a mail account](#find-a-mail-account) |
| Add a relay | [Add a mail account](#add-a-mail-account) |
| Make an account usable | [Verify an account](#verify-an-account) |
| Change or remove an account | [Change or delete an account](#change-or-delete-an-account) |

## Before you begin

- **Email (SMTP)** opens in Platform administration. See [Realms and scopes](../concepts/realms-and-scopes.md).
- The relay password stored as a secret, when the relay asks for one. The account accepts only a stored secret, never a typed password. See [Store and rotate secrets](manage-secrets.md).

## Find a mail account

<figure><picture><source srcset="../.gitbook/assets/platform-ops-smtp-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-smtp.webp" alt="The Email (SMTP) page listing three mail accounts with their relay, sender, status, the emails each one sends and the last test"></picture><figcaption><p>Mail accounts</p></figcaption></figure>

Each row shows the **Account** name, its **Relay**, the **From** address, its **Status** and the **Last test**.

1. **Status**: shows only the accounts that are **Verified**, **Needs verification**, **Test failed** or **Disabled**. **Used for**, beside it, keeps the accounts that send one kind of email.
2. **Add account**: adds a mail account. See [Add a mail account](#add-a-mail-account).
3. **Used for**: the emails the account sends. An account without any reads **Unassigned** and sends nothing.
4. **Test & verify**: in the menu that opens when you select an account's row. It sends a test message through the account. See [Verify an account](#verify-an-account). **Edit** and **Delete** are in the same menu.

## Add a mail account

<figure><picture><source srcset="../.gitbook/assets/platform-ops-smtp-account-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-smtp-account.webp" alt="The Add SMTP account sheet with the account name, the relay host, port, encryption and timeout, and the Add account button"></picture><figcaption><p>Add a mail account</p></figcaption></figure>

1. **Account name**: a unique name in lowercase letters, numbers, hyphens or underscores, for example `alerts-mail`. It cannot change later.
2. **Host**: the relay, for example `smtp.example.com`. Enter its **Port** beside it: 587 for STARTTLS, 465 for TLS, 25 for none.
3. **Encryption**: **STARTTLS**, **TLS** or **None**. Set the **Timeout (seconds)** beside it.
4. **Add account**: saves the account. Saving never sends a test message.

Lower in the sheet:

| Section | What you set |
| --- | --- |
| **Authentication** | The **Username** and the **Password**, chosen from the stored secrets. Leave both empty for a relay that needs no sign-in. |
| **Sender** | The **From email**, the **From name** and an optional **Reply-to email (optional)**. |
| **Used for** | The emails this account sends: **Default / other**, **Reports**, **MFA codes**, **Activation links**, **Password resets**, **Invitations** and **Notifications**. **Default / other** sends every email that no other account is chosen for. |

Each kind of email is sent through one account. Choosing a kind that another account sends moves it: the sheet names what saving moves.

## Verify an account

1. Select the account's row, then **Test & verify**.
2. Enter the **Test recipient**.
3. Select **Send test email**.

When the relay accepts the message, the account reads **Verified**. A relay that accepts the message has not yet delivered it, so check that it arrived. Changing the relay, the sender or the credentials asks for a new test; changing only what the account is used for does not.

{% hint style="success" %}
Once an account that sends password resets is verified, **Forgot your password?** appears on the sign-in page. Once one that sends sign-in codes is verified, **Email code** can be used as a second sign-in step.
{% endhint %}

## Change or delete an account

Select the account's row, then **Edit** to change it and **Save changes**. To stop an account from sending, clear what it is used for, or clear **Enabled**.

Select **Delete** in the same menu to remove an account. Only an account that sends nothing can be deleted: clear or move its uses first. The stored secret stays in **Secrets**.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Email (SMTP)**, add, change, test and delete accounts | `smtp:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Test failed** | The relay refused the test message. | Check the host, port, encryption, credentials and sender, then test again. |
| "Choose a stored secret; passwords cannot be entered here" | The password field needs a stored secret. | Store the password in **Secrets**, then choose it. See [Store and rotate secrets](manage-secrets.md). |
| **Delete** cannot be selected | The account still sends some emails. | Edit it and clear or move its uses first. |
| "Clear the assignments before disabling this account" | A disabled account cannot keep its uses. | Clear what it is used for, then clear **Enabled**. |
| Users get no invitations or codes | No verified account sends that kind of email. | Choose it on a verified account, or verify the account that sends it. |

## Next steps

- [Set up multi-factor authentication](../account/set-up-mfa.md)
- [Add a user](../identity/add-a-user.md)
- [Set your notification preferences](../notifications/notification-preferences.md)
