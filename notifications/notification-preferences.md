---
description: "Choose which notifications also reach you by email, from which severity, about which topics, and hold optional emails during quiet hours."
tags: [Platform, Notifications, Preferences]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Set your notification preferences

Your notification preferences apply to your own account only. They decide which notifications also reach you by email, and when optional emails wait. The bell and the inbox always show every notification.

## Before you begin

- For email, a verified address on your account, and a verified mail account on the platform. See [Manage your profile and preferences](../account/manage-your-profile.md) and [Configure email delivery](../administration/configure-smtp.md).

## Choose what is emailed

<figure><picture><source srcset="../.gitbook/assets/platform-ops-notification-preferences-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-notification-preferences.webp" alt="The notification preferences of the account with email notifications, the minimum severity and the addresses that receive alerts"></picture><figcaption><p>Notification preferences</p></figcaption></figure>

Open **Account** and go to **Email delivery**, or select **Notification settings** in the inbox.

1. **Email notifications**: sends optional notifications to your addresses. Required account security notices are always sent.
2. **Minimum severity**: **Info**, **Low**, **Medium**, **Warning**, **High** or **Critical**. A notification below it is not emailed.
3. **Addresses that receive alerts**: the verified addresses that get the emails. **Manage alert addresses** changes them.

Under **Topics**, choose what you are emailed about, for example **Announcements** from your administrators, **Secrets** that are created, rotated or about to expire, **Email senders** that were verified or fail, and **SMTP relay** test messages and failures. Each product adds its own topics. Save with the **Save changes** bar.

## Set quiet hours

1. Under **Quiet hours**, turn on **Use quiet hours**.
2. Set the **Start time**, the **End time** and the **Time zone** of the window. It repeats every day.
3. Keep **Let critical notifications through** on to receive critical notifications during the window too.
4. Save with the **Save changes** bar.

Optional emails wait until the window ends. A notification can expire while it waits.

## Who can do what

Every signed-in person can set their own preferences. No permission is needed.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "No verified address receives alerts yet." | Your account has no verified address for alerts. | Select **Manage alert addresses** and verify one. |
| "Email notifications are off. These choices apply once you turn them on." | **Email notifications** is off. | Turn it on. |
| No email arrives | No verified mail account sends notifications, or the notification is below your minimum severity. | Ask an administrator to check **Email (SMTP)**, or lower the minimum severity. |
| "Notification preferences are unavailable." | The Console could not read your preferences. | Reload the page. |

## Next steps

- [Read and manage notifications](notification-center.md)
- [Configure email delivery](../administration/configure-smtp.md)
- [Manage your profile and preferences](../account/manage-your-profile.md)
