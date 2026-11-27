---
description: "Review and revoke Node and Indexer install tokens, and generate the uninstall tokens that Tamper Protection requires."
tags: [Platform, Infrastructure, Enrollment, Tamper Protection]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage install and uninstall tokens

Install tokens enroll hosts. Uninstall tokens authorize removing Node or Indexer software from a host when Tamper Protection is on. Both pages have an **Install Tokens** and an **Uninstall Tokens** tab: **Infrastructure** > **Nodes** for Nodes and **Infrastructure** > **Indexers** for Indexers.

## Before you begin

- `nodes:manage` to revoke Node install tokens and to generate or revoke Node uninstall tokens. See [Permissions](../reference/permissions.md).
- `indexers:manage` for the Indexer tabs. The Control Plane checks `indexers:enroll` for Indexer enrollment and uninstall token routes. See [Permissions](../reference/permissions.md).
- For uninstall tokens, a Node Policy with Tamper Protection on. See [Create and publish a Node Policy](publish-a-node-policy.md).

## Review install tokens

Install tokens are created only by Add Node and Add Indexer. The **Install Tokens** tab lists each token with its **Name**, **Roles** or **Product**, **Uses**, **Status** and **Expires**. A Node token's status is `active`, `used`, `revoked` or `expired`.

## Revoke an install token

1. On **Install Tokens**, select **Revoke** on an active token.
2. Confirm with **Revoke token**.

The token can no longer enroll a host. Nodes already enrolled with it keep their identities, and the enrollment history is retained. On the Indexer tab, **Delete** removes a token that was never used.

## Generate an uninstall token

1. On **Uninstall Tokens**, select **Generate token**.
2. Copy the token and the command for the host from **Uninstall token generated**. The token is shown once.
3. Select **Done**.

The Console issues a token that is valid for any Node, for 30 days. Run the command on the host:

{% tabs %}
{% tab title="Windows" %}
{% code title="Administrator PowerShell" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\uninstall.ps1" -UninstallToken '<uninstall token>'
```
{% endcode %}
{% endtab %}
{% tab title="Linux" %}
{% code title="Root shell" %}
```bash
sudo /opt/PolarStrike/Suite/Node/uninstall.sh --uninstall-token '<uninstall token>'
```
{% endcode %}
{% endtab %}
{% endtabs %}

For an Indexer, the paths use `Suite\Indexer` and `Suite/Indexer`.

## Revoke an uninstall token

Select **Revoke** on the token and confirm with **Revoke**. The token stops authorizing removal immediately. To revoke several, select them and use the bulk action. Tokens that are not active are skipped.

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Manage a Node](manage-a-node.md)
- [How enrollment works](../concepts/how-enrollment-works.md)
