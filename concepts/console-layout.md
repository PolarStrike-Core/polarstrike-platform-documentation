---
description: "Find your way around the Console: the top bar, the navigation sheet, the app switcher, global search, the banners and the lock screens."
tags: [Platform, Console, Navigation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Console layout and navigation

Every Console page shares one frame: a top bar, a status region for banners, and the page content. This page names each part as the Console labels it.

## Top bar

From left to right, the top bar holds:

| Control | What it does |
| --- | --- |
| **Open navigation menu** | Opens the navigation sheet of the current product. |
| **PolarStrike Console** logo | Opens the home page of the current product. |
| Global search | Finds pages and objects. See [Global search](#global-search). |
| Scope selector | Switches between your sign-in scope, **Platform** and each realm where you hold a role. See [Switch realm or platform scope](../realms/switch-scope.md). |
| **Ask Vela** | Opens the Vela workspace. See [Ask Vela from the Console](../vela/ask-vela.md). |
| Notification bell | Opens the **Notifications** popover. See [Read and manage notifications](../notifications/notification-center.md). |
| **Change color theme** | Sets **Light**, **Dark** or **System**. |
| User menu | Holds **Account**, **Documentation**, **API documentation**, **Settings** (when the current product has a settings page you may open) and **Logout**. |

The first focusable element on every page is **Skip to main content**. It appears when it receives keyboard focus.

## Navigation sheet and app switcher

**Open navigation menu** opens the navigation sheet. At its top, the app switcher shows the current product. Select it to choose another one. The switcher has two groups:

- **Products** lists the products that are installed and licensed. A badge shows a license condition: **Status unavailable**, **Not licensed**, **Locked**, **Read-only**, **License expired** or **Grace period**.
- **Administration** lists **Infrastructure** and **Management**.

Below the switcher, **Jump to…** filters the sections of the current product. **Recently viewed** lists your recent pages, and the **Everywhere** toggle widens the list to every product. The pinned **Account** group holds **Account**, **Approvals**, **Ask Vela** and **Notifications**. The footer links to **Documentation**.

The Console shows only the navigation items whose permission you hold. When you open a page you may not see, the Console returns you to the last page you could open, or to **Account**, with the banner **You do not have permission to access that page.**

## Global search

Select the search box or press `Ctrl+K` (`Cmd+K` on macOS). Its placeholder reads **Find apps, nodes, policies, events, dashboards, and more**.

| You type | The search shows |
| --- | --- |
| Nothing | **Recently viewed** and **Jump to** shortcuts |
| One character or more | **Pages** you may open, up to six |
| Two characters or more | Objects in groups such as Dashboards, Security Policies, Detection Rules, Alerts, Polaris Alerts, Nodes, Indexers, Indexes, Data Views, Users, Roles, Connected Apps and Integrations, up to six per group with **View all** |

The last row, **Telemetry**, searches Telemetry for your text in Atlas Discover. On Forecast routes, Forecast replaces the box with its own intelligence search.

## Status region

Banners appear under the top bar, most severe first:

| Banner | When it appears | Link |
| --- | --- | --- |
| Notification banner | An unread notification is meant for the banner surface | **View**, and a button to mark it read |
| License banner | A licensing condition needs attention. See [Licensing states](licensing-states.md). | **Review licensing** |
| Degraded Nodes banner | More than two Nodes report degraded health: **N nodes report degraded health.** | **Review nodes** |

## Lock screens

When you open a product whose license does not allow it, the Console shows a lock screen in place of the page: **{Product} is not licensed**, **{Product} is locked**, **{Product} is unavailable** or **{Product} access could not be confirmed**. Management and Infrastructure pages are never locked this way. See [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md).

## Session and connection screens

| Screen | Meaning |
| --- | --- |
| **Cannot reach the control plane** | The Control Plane did not answer. You are still signed in, and the Console retries every 5 seconds. |
| **Selected scope unavailable** | The scope you chose could not be confirmed. Select **Return to sign-in scope**. |
| Sign-in page with **You were signed out after a period of inactivity.** | Your session reached the idle timeout. |

## Related

- [Data tables](../reference/data-tables.md)
- [Error messages and codes](../reference/error-codes.md)
- [Realms and scopes](realms-and-scopes.md)
