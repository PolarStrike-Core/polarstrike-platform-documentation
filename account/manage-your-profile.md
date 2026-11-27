---
description: "Change your display name, avatar and email addresses, and set your appearance, region and workspace preferences."
tags: [Platform, Account, Preferences]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage your profile and preferences

Open **Account** from the user menu. Use **Profile** for your name, avatar and email addresses, **Preferences** for Console defaults, and **Notifications** for email severity and quiet hours. **Security** contains password and MFA settings. **Sessions** lists your signed-in clients.

## Before you begin

- A signed-in Console session. Every user can open **Account**; it needs no permission. See [Sign in to the Console](sign-in.md).
- For email verification links, a verified SMTP relay. See [Configure email delivery](../administration/configure-smtp.md).

## Read the overview

**Overview** shows your name with **Account ready** or **{n} actions recommended**, your roles, your tenant and your permission count. Its cards report your **Password**, **Multi-factor**, **Recovery** and **Active sessions** posture, with shortcuts **Enable MFA**, **Review sessions** and **Tune console defaults**.

## Change your name and avatar

1. Go to **Profile**.
2. Edit **Display name** (up to 120 characters) or **Username** (up to 64 characters).
3. Select **Save changes**. The Console shows **Profile updated**.

To change the avatar, select **Upload image** and choose a PNG, JPEG, WebP or GIF file up to 2 MB, or choose a swatch under **Pick an initials colour**.

## Add and verify an email address

You can hold up to 5 addresses. A verified address can receive sign-in codes and alerts, or become your primary address for recovery and sensitive actions.

1. In **Email addresses**, enter the address and select **Add email**.
2. Select **Verify** on the new address. The Console sends a verification link.
3. Open the link. The Console shows **Email verified**.

To make a verified address primary, select **Make primary** and enter the 6-digit code sent to your current primary address, then select **Confirm**. **Receive alerts** turns alert email on or off for an address.

## Set your preferences

1. Go to **Preferences**.
2. Set the fields you need:

| Group | Field | Values |
| --- | --- | --- |
| Appearance | **Theme** | Match system, Light, Dark |
| Appearance | **Density** | Comfortable, Compact |
| Appearance | **Navigation sidebar** | Remember last state, Always expanded, Always collapsed |
| Appearance | **Chart palette** | Match theme, Light, Dark |
| Language & region | **Locale** | A BCP 47 tag, for example `en-US` |
| Language & region | **Timezone** | An IANA name, for example `UTC` or `Europe/Berlin` |
| Workspace defaults | **Landing page** | The path opened after sign-in, for example `/atlas/discover` |
| Workspace defaults | **Default time range** | The window new views open with, for example `now-24h` |
| Telemetry & log streams | **Dashboard refresh** | 5 to 3600 seconds |
| Telemetry & log streams | **Stream buffer limit** | 100 to 5000 events |
| Telemetry & log streams | **Auto-scroll live streams** | On or off |

3. Select **Save preferences**. The preferences apply to your account on every device.

## Next steps

- [Set up multi-factor authentication](set-up-mfa.md)
- [Review your sessions](review-your-sessions.md)
- [Set your notification preferences](../notifications/notification-preferences.md)
