---
description: "Choose which notifications also reach you by email, set a minimum severity, and pause email during quiet hours."
tags: [Platform, Notifications, Preferences]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Set your notification preferences

**Notification settings** holds preferences for your own account only. They decide which notifications also reach you by email, and when email pauses.

## Before you begin

- A signed-in Console session. The preferences need no permission. See [Sign in to the Console](../account/sign-in.md).
- For email, a verified SMTP relay and a verified email address on your profile. See [Configure email delivery](../administration/configure-smtp.md) and [Manage your profile and preferences](../account/manage-your-profile.md).

## Set delivery preferences

1. Open **Account** and select **Notifications**. You can also open **Notification settings** from the bell.
2. Under **Delivery preferences**, tick **Email notifications when SMTP is verified** to receive notifications by email.
3. Choose the **Minimum severity**: **Info**, **Low**, **Medium**, **High** or **Critical**. A notification ranked below it is not emailed.
4. Select **Save preferences**. The Console shows **Notification preferences saved**.

Your notification inbox remains available from the bell. Password and MFA security notices have their own delivery rules.

## Set quiet hours

1. Under **Quiet hours**, tick **Enable quiet hours**.
2. Set **Start time** and **End time**. The defaults are 22:00 and 07:00.
3. Enter the **Timezone** as an IANA name, for example `Europe/Berlin`. The default is `UTC`.
4. Keep **Allow critical override** ticked to let critical notifications through.
5. Select **Save preferences**.

At the end of quiet hours, delivery resumes for notifications that are still current. A notification can expire while email is paused.

## Errors

| Message | Meaning |
| --- | --- |
| `VALIDATION_001` "invalid timezone" | The timezone is not an IANA name. |
| `VALIDATION_001` "invalid quiet hours start_time" | The time is not in 24-hour `HH:MM` form. |

## Next steps

- [Read and manage notifications](notification-center.md)
- [Configure email delivery](../administration/configure-smtp.md)
- [Manage your profile and preferences](../account/manage-your-profile.md)
