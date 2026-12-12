---
description: "Review and revoke the install tokens that enroll Nodes and Indexers, and generate the uninstall tokens that Tamper Protection requires to remove software from a host."
tags: [Platform, Infrastructure, Enrollment, Tamper Protection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-11"
---

# Manage install and uninstall tokens

An install token enrolls hosts. Add Node creates a one-time token for one host or, with **Many hosts**, one token for a set number of Nodes. Add Indexer creates a one-time token. An uninstall token lets someone remove the software from a host when Tamper Protection is on. Both have their own tab on **Infrastructure**, **Nodes** for Nodes and on **Infrastructure**, **Indexers** for Indexers.

## Review install tokens

<figure><picture><source srcset="../.gitbook/assets/platform-ops-install-tokens-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-install-tokens.webp" alt="The Install Tokens tab listing Node install tokens with their roles, uses, status and expiry, and the Revoke button of the active token"></picture><figcaption><p>Install Tokens</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select the **Install Tokens** tab. It lists every install token of the tenant with its name, roles and **Expires** time. Tokens are created only by Add Node and Add Indexer, so the tab has an **Add Node** button and no other way to make one.

1. **Status**: the filter that keeps tokens in the states you pick: **Active**, **Used**, **Revoked** or **Expired**.
2. **Uses**: how many hosts the token admitted, out of how many it allows. A one-host token allows one use and lasts one hour. A **Many hosts** token allows the count and lasts the lifetime chosen in Add Node.
3. **Status**: **Active** until every use is taken (**Used**), the token is revoked, or it expires.
4. **Revoke**: stops an active token at once. Confirm with **Revoke token**.

A revoked token can no longer enroll a host. Nodes already enrolled with it keep their identities, and the enrollment history stays. Revoke a **Many hosts** token as soon as its rollout is done: closing Add Node does not end it. See [Deploy Nodes at scale](deploy-nodes-at-scale.md). On the Indexers tab, **Delete** removes a token that was never used.

## Review uninstall tokens

<figure><picture><source srcset="../.gitbook/assets/platform-ops-uninstall-tokens-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-uninstall-tokens.webp" alt="The Uninstall Tokens tab listing uninstall tokens by prefix, the Node each one is for, status, expiry and creation time"></picture><figcaption><p>Uninstall Tokens</p></figcaption></figure>

Select the **Uninstall Tokens** tab. It lists every uninstall token by the first characters of the token only, with its expiry and creation time.

1. **Generate token**: creates a token valid for any Node for 30 days. See [Generate an uninstall token](#generate-an-uninstall-token).
2. **Node**: the Node the token is for, or any Node.
3. **Status**: **Active**, **Revoked** or **Expired**.
4. **Revoke**: stops the token at once. To revoke several, select them and use the bulk action; tokens that are not active are skipped.

## Generate an uninstall token

1. On **Uninstall Tokens**, select **Generate token**.
2. **Uninstall token generated** shows the token and the commands for the host, for Windows in an Administrator PowerShell and for Linux in a root shell. The token is shown once: copy what you need now.
3. Select **Done**.

Run the command on the host. Each command calls the uninstaller in the installation folder with the token. For an Indexer, the commands use the Indexer folder instead of the Node folder.

{% hint style="info" %}
An uninstall token is needed only when the host's Node Policy has **Require an uninstall token to remove assigned Nodes** on, under **Tamper Protection**. See [Create and publish a Node Policy](publish-a-node-policy.md#edit-and-save-a-draft).
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Revoke a Node install token, or generate and revoke Node uninstall tokens | `nodes:manage` |
| The same on the Indexer tabs | `indexers:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The uninstaller on the host refuses to remove the software | Tamper Protection is on and the token is missing, expired, revoked or for another Node. | Generate a new token and run the command again. |
| **Generate token** cannot be selected | You lack the permission to manage Nodes. The tooltip says so. | Ask an administrator. |
| A token you need was revoked | Revoking cannot be undone. | Start a new Add Node or Add Indexer for a new install token, or generate a new uninstall token. |

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Deploy Nodes at scale](deploy-nodes-at-scale.md)
- [Manage a Node](manage-a-node.md)
- [How enrollment works](../concepts/how-enrollment-works.md)
