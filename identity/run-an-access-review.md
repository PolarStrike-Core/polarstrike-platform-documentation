---
description: "Start an access review campaign, read the risky access it captures, and record a decision for each finding."
tags: [Platform, Identity, Access review]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Run an access review

An access review checks the risky access in a tenant: people with unlimited roles, people without a second sign-in factor, API keys nobody has used for months, and role assignments that have expired. A campaign captures that access as it is when you start it. A reviewer then records a decision for each finding.

{% hint style="info" %}
A decision records your certification. It changes no access by itself: make the change on the user, the API key or the role afterwards.
{% endhint %}

| You want to | Read |
| --- | --- |
| See past and open campaigns | [Find your campaigns](#find-your-campaigns) |
| Start a review | [Start a campaign](#start-a-campaign) |
| Follow a campaign's progress | [Follow a campaign](#follow-a-campaign) |
| Decide the findings | [Read the findings](#read-the-findings) and [Record a decision](#record-a-decision) |
| Change the access | [Act on the decisions](#act-on-the-decisions) |

## Before you begin

- A second reviewer for findings about your own access: nobody decides a finding about themselves.

## Who can do what

| Action | Permission |
| --- | --- |
| Open **Access Review** and read campaigns | `access_review:read` |
| Start a campaign and record decisions | `access_review:manage` |
| Choose a reviewer for a campaign | `users:read` |

## Find your campaigns

<figure><picture><source srcset="../.gitbook/assets/platform-access-review-campaigns-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-review-campaigns.webp" alt="The Access review page with search, the Status and Reviewer filters, Start access review, and each campaign with its status, decisions, reviewer and dates"></picture><figcaption><p>Access review campaigns</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Access Review**.

1. **Search campaigns** finds a campaign by name.
2. **Status** shows only **Open**, **Completed** or **Superseded** campaigns.
3. **Reviewer** shows only the campaigns of one reviewer, or those any authorized reviewer can decide.
4. **Start access review** starts a new campaign.
5. **Decisions** shows how many findings have a decision, out of all the findings of the campaign.

Select a campaign to open it. A completed or superseded campaign keeps its evidence and decisions, read-only.

## Start a campaign

<figure><picture><source srcset="../.gitbook/assets/platform-access-start-review-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-start-review.webp" alt="The Start access review dialog with the campaign name, an optional reviewer and an optional due date"></picture><figcaption><p>Start an access review</p></figcaption></figure>

Select **Start access review**. A dialog opens.

1. **Name** names the campaign. It starts as **Access review** and today's date.
2. **Reviewer (optional)** is the one person who may decide the findings. Leave **Any authorized reviewer** to let anyone with `access_review:manage` decide.
3. **Due date (optional)** is the day decisions are due, at most 365 days away. They are due at the end of that day.
4. **Start access review** captures the risky access now and opens the new campaign.

Starting a campaign supersedes a campaign that is still open. Its evidence and decisions are kept.

## Follow a campaign

<figure><picture><source srcset="../.gitbook/assets/platform-access-review-campaign-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-review-campaign.webp" alt="An open access review campaign with its status, decisions recorded, findings awaiting a decision, reviewer, dates and certification, and the link to its findings"></picture><figcaption><p>An access review campaign</p></figcaption></figure>

Open the campaign. **Campaign** shows where it stands.

1. **Decisions** counts the findings that have a decision.
2. **Awaiting a decision** counts the findings still to decide.
3. **Reviewer** is who may decide, or **Any authorized reviewer**.
4. **Due** is when decisions are due, or **Not set**.
5. **Certified** shows when every finding was decided and the campaign was certified.
6. **Findings**, under **On this page**, jumps to the findings.

## Read the findings

<figure><picture><source srcset="../.gitbook/assets/platform-access-review-findings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-review-findings.webp" alt="The findings of an access review campaign with the Decision filter, and each finding with its principal, risk and decision"></picture><figcaption><p>The findings of a campaign</p></figcaption></figure>

1. **Decision** shows only the findings **Awaiting a decision**, or only those **Decided**.
2. **Finding** is the kind of risky access found. See the table below.
3. **Principal** is the user, API key or role assignment the finding is about.
4. **Risk** is **High**, **Medium** or **Low**.
5. **The decision**, once recorded, shows in its column, with when it was **Decided**.

| Finding | Risk | Found when |
| --- | --- | --- |
| **Wildcard role binding** | High | A user holds a role that allows every action, directly or through a group. |
| **No mfa** | Medium | An active user has no second sign-in factor and no passkey. |
| **Stale api key** | Medium | An active API key was not used for more than 90 days. |
| **Expired binding** | Low | A role assignment has passed its end date. |

## Record a decision

<figure><picture><source srcset="../.gitbook/assets/platform-access-review-finding-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-review-finding.webp" alt="A finding of an access review with the principal and its decision, the five decision buttons, and the evidence captured when the campaign started"></picture><figcaption><p>Decide a finding</p></figcaption></figure>

Select a finding.

1. **Finding** shows who or what it is about, and its decision so far.
2. **Keep** certifies the access as it is. It is recorded at once.
3. **Reduce**, **Recommend revoke**, **Require MFA** and **Recommend disable** each ask for a **Reason** first, up to 500 characters. The reason is kept with the decision.
4. **Snapshot evidence** is what the campaign captured about this finding when it started.

The Console then shows **Access decision recorded**. Once every finding has a decision, the campaign is **Completed** and certified.

## Act on the decisions

| Decision | Where to act |
| --- | --- |
| **Reduce** or **Recommend revoke** on a role | Remove the assignment from the role's page. See [Assign a role](assign-a-role.md). |
| **Require MFA** | Ask the person to set up a second factor, or require one for everyone. See [Set up multi-factor authentication](../account/set-up-mfa.md) and [Set the tenant Security Policy](../administration/set-the-security-policy.md). |
| **Recommend disable** | Disable the account. See [Manage a user account](manage-a-user.md). |
| A stale API key | Rotate or delete the key. See [Create an API key](create-an-api-key.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You cannot certify your own access.** on the decision buttons | The finding is about you. | Ask another reviewer to decide it. |
| **Only this campaign's assigned reviewer can record decisions.** | The campaign has a reviewer, and it is not you. | Ask the reviewer, or start a campaign without one. |
| **Give a reason for any decision other than keep.** | The **Reason** is empty. | Explain the decision. |
| **This finding already has a recorded decision. Refresh the campaign to see it.** | Someone decided it first. | Refresh the page. |
| **This campaign is closed; its evidence is read-only.** | The campaign was completed or superseded. | Decide the findings in the newest campaign. |
| **The due date must be in the future and at most 365 days away.** | The **Due date (optional)** is in the past or too far ahead. | Pick another day. |

## Next steps

- [See who has access](access-overview.md)
- [Manage a user account](manage-a-user.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
