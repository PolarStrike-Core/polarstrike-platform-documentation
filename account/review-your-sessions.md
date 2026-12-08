---
description: "See every browser, command line tool, script and scanner signed in to your account, and revoke the ones you do not recognize."
tags: [Platform, Account, Sessions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Review your sessions

Every time a browser, the command line tool, a script or a scanner signs in to your account, it opens a session. The **Sessions** section of your account lists them all, so you can spot one you do not recognize and sign it out.

## Before you begin

- A signed-in Console session. See [Sign in to the Console](sign-in.md).

## Read your sessions

<figure><picture><source srcset="../.gitbook/assets/platform-access-account-sessions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-account-sessions.webp" alt="The Sessions section of the Account page listing this device, another browser, the command line tool and a script, with search and Revoke other sessions"></picture><figcaption><p>Your sessions</p></figcaption></figure>

Open the user menu, select **Account**, then **Sessions** in the list of sections.

1. **Search by client or IP address…** finds a session by what signed in or where from. The filters next to it narrow the list by status and client type.
2. **Revoke other sessions** signs out every client except the one you are using.
3. **This device** marks the session of the browser you are reading this in. Other rows name the kind of client, such as **CLI tool**, **HTTP library**, **Security scanner** or **Unrecognized client**.
4. **Status** shows whether a session is active, expired or revoked. **Signed in** and **Expires / revoked** show when it started and when it ends or ended.

## Revoke sessions

To sign out every client except this one:

1. Select **Revoke other sessions**.
2. Confirm with **Revoke**, followed by the number of sessions.

To sign out only some clients:

1. Tick their rows.
2. Select **Revoke selected**, then confirm.

Each revoked client must sign in again. Your current session and sessions already revoked are left as they are. To end your own session, use **Logout** in the user menu.

{% hint style="danger" %}
If you find a session you do not recognize, revoke it, change your password and add a second sign-in method. See [Set up multi-factor authentication](set-up-mfa.md).
{% endhint %}

## How long a session lasts

A session ends after a period without activity, and after a maximum time in any case. Your tenant's Security Policy sets both. When a session ends, the sign-in page says **You were signed out after a period of inactivity.** or **Your session expired.** Changing your password signs out your other sessions.

## Next steps

- [Set up multi-factor authentication](set-up-mfa.md)
- [Manage your profile and preferences](manage-your-profile.md)
- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
