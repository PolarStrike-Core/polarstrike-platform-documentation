---
description: "Start an access review campaign, read the risky principals it finds, and record a certification decision for each finding."
tags: [Platform, Identity, Access review]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Run an access review

An access review certifies risky principals: users with wildcard grants, users without MFA, stale API keys and expired bindings. A campaign captures the evidence when it starts. Reviewers record a decision for each finding. A decision records your certification and changes no access: apply access changes separately on the account, key or role page.

## Before you begin

- `access_review:read` to open **Access Review**, and `access_review:manage` to start a campaign. See [Permissions](../reference/permissions.md).
- A second reviewer for findings about your own access, because you cannot decide a finding about yourself. See [Assign a role](assign-a-role.md).

## Start a campaign

1. Open **Management** > **Access Review**.
2. Select **Start access review**. The campaign is named **Access review {date}**.

A new campaign supersedes unfinished campaigns and preserves their evidence. Choose a campaign in **Campaign** to review it. A closed campaign is read-only.

## Read the findings

The indicator cards count **Users with wildcard grants**, **No MFA**, **Stale API keys**, **Expired bindings** and **Service accounts**.

| Finding | Risk | Raised when |
| --- | --- | --- |
| `wildcard_role_binding` | high | A user holds a `*` allow |
| `no_mfa` | medium | A user has no second factor |
| `stale_api_key` | medium | An API key was not used for more than 90 days |
| `expired_binding` | low | A role binding has expired |

Filter with **Findings**: **All findings**, **Awaiting a decision** or **Decided**. Select **View evidence** to see the snapshot captured when the campaign started.

## Record decisions

Select a decision on the finding: **Keep**, **Reduce**, **Recommend revoke**, **Require MFA** or **Recommend disable**. The Console shows **Access decision recorded**, and a chip shows the decision.

{% hint style="warning" %}
The Control Plane records every decision other than **Keep** only with a reason. The Access Review page does not collect a reason, so only **Keep** is recorded from the page. The other decisions return `VALIDATION_001` with "Give a reason for any decision other than keep."
{% endhint %}

## Act on the findings

| Finding | Where to act |
| --- | --- |
| Wildcard grant, expired binding | The role's **Assigned to** table. See [Assign a role](assign-a-role.md). |
| No MFA | Ask the user to enroll, or enforce MFA. See [Set the tenant Security Policy](../administration/set-the-security-policy.md). |
| Stale API key | Rotate or delete the key. See [Create an API key](create-an-api-key.md). |

## Errors

| Message | Meaning |
| --- | --- |
| "You cannot decide a finding about your own access. Another reviewer must decide it." | Ask another reviewer. |
| "This finding already has a recorded decision. Refresh the campaign to see it." | Someone decided it first. |
| "This campaign is closed; its evidence is read-only." | Start a new campaign. |

## Next steps

- [Assign a role](assign-a-role.md)
- [Manage a user account](manage-a-user.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
