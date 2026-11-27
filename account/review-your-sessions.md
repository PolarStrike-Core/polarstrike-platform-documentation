---
description: "See every browser, CLI, script and scanner signed in to your account, and revoke the ones you do not recognize."
tags: [Platform, Account, Sessions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review your sessions

**Account** > **Sessions** lists the authenticated clients connected to your account, including browsers, CLIs, scripts and scanners. Your current session is pinned at the top.

## Before you begin

- A signed-in Console session. See [Sign in to the Console](sign-in.md).

## Read the sessions table

| Column | Shows |
| --- | --- |
| **Client** | The client type: **This device**, **CLI tool**, **HTTP library**, **Security scanner**, **Bot / crawler** or **Unrecognized client** |
| **IP address** | The address, with **Copy IP address** |
| **Status** | Active, Expired or Revoked |
| **Signed in** | When the session started |
| **Expires / revoked** | When it ends or ended |

Search with **Search by client or IP address…**, or filter by **Status** and **Client type**. The table shows 10 sessions per page by default.

## Revoke sessions

To sign out every client except this one:

1. Select **Revoke other sessions**.
2. Confirm with **Revoke {n}**.

To sign out chosen clients:

1. Select the rows.
2. Select **Revoke selected** and confirm with **Revoke {n}**.

Each revoked client must authenticate again. Your current session and sessions already revoked are skipped.

{% hint style="danger" %}
If you find a session you do not recognize, revoke it, then change your password and add a second factor. See [Set up multi-factor authentication](set-up-mfa.md).
{% endhint %}

## Next steps

- [Set up multi-factor authentication](set-up-mfa.md)
- [Manage your profile and preferences](manage-your-profile.md)
- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
