---
description: "Enroll a host as a Node with a published Node Policy, a one-time token and the join command, and confirm its first heartbeat."
tags: [Platform, Infrastructure, Nodes, Enrollment]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Enroll a Node

A Node is a host that runs the roles of its Node Policy. **Add Node** opens a sheet that issues a one-time token, builds the join command and waits for the host to connect. The Node record exists only once the host connects with that token.

## Before you begin

- `nodes:read` to open **Nodes**, and `nodes:manage` to issue an enrollment token. See [Permissions](../reference/permissions.md).
- A published Node Policy whose roles all belong to licensed products. See [Create and publish a Node Policy](publish-a-node-policy.md).
- A published, verified `node-suite` release in the format you will install. See [Publish installer artifacts](publish-installers.md).
- Root or Administrator access to the host, and a network path from the host to the Control Plane. See [How enrollment works](../concepts/how-enrollment-works.md).

## Open the sheet and choose the placement

1. Open **Infrastructure** > **Nodes** and select **Add Node**.
2. In **Node policy (required)**, choose a published policy. The roles of the Node come from it.
3. If the policy includes the `gateway` role, you can enter **Initial upstream URL (optional)**, for example `http://127.0.0.1:11434` for a model server on the same host. Leave it blank to enroll fail-closed and add routes later.
4. In **Node group (optional)**, keep **Default group** or choose a group.
5. Choose the **Operating system**, the **Package** and the **Version**. The sheet starts at the newest published package. A package that is not published is marked so and cannot be chosen.

Once the policy and the package are chosen, the sheet issues the token automatically: one use, valid for 1 hour. Changing the policy, group or upstream URL issues a new one. Changing the package does not.

When no Node package is published, the sheet says so and links to **System** > **Software**.

## Run the join command

{% tabs %}
{% tab title="Linux" %}
Under **Run in a root shell**, select **Copy command** and run it on the host. The command downloads the installer the Control Plane authorizes, checks its SHA-256 digest and enrolls with the token.
{% endtab %}
{% tab title="Windows ZIP" %}
Under **Run in PowerShell (Administrator)**, select **Copy command** and run it on the host. If the installer changed since you copied the command, it stops with "Installer changed. Copy a fresh command."
{% endtab %}
{% tab title="Windows MSI" %}
Select **Download {package} {version}** and open the MSI on the host. Under **Open the downloaded MSI**, copy **Control Plane host**, **HTTPS port**, **Machine host**, **Machine HTTPS port**, **Enrollment token** and **Node roles** into the installer's Enrollment page. Keep the sheet open during installation.
{% endtab %}
{% endtabs %}

## Wait for the Node to connect

The sheet shows **Waiting for Node to connect…** and checks every 3 seconds. The host must reach the enrollment address shown. When that address is this machine's own, such as `127.0.0.1`, the sheet says that only this machine can enroll: open the Console at the Control Plane's own address to enroll another host.

When the Control Plane confirms the identity and the first authenticated heartbeat, the sheet shows **Node enrolled!** with "It is now visible in the Nodes list." Select **Done**.

{% hint style="warning" %}
Select **Cancel** before the host connects and the unused token is revoked. After the Node connects, closing the sheet keeps its enrollment.
{% endhint %}

<figure><picture><source srcset="../.gitbook/assets/platform-nodes-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-nodes.png" alt="The Nodes list with an enrolled Node, its roles, Node Policy, policy application, health and last heartbeat"></picture><figcaption><p>The Nodes list with the enrolled Node.</p></figcaption></figure>

## If enrollment needs attention

The sheet shows **Enrollment needs attention** with the Control Plane's code. Common causes:

| State | Meaning | What to do |
| --- | --- | --- |
| Token expired | The token expired without an issued identity. | Select **New token**. |
| Token revoked | The token was revoked without an issued identity. | Select **New token**. |
| More than one identity is linked to this token | The token was used more than once. | Review the enrollment history before continuing. |

See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md) for every state.

## Next steps

- [Manage a Node](manage-a-node.md)
- [Group Nodes](group-nodes.md)
- [Manage install and uninstall tokens](manage-tokens.md)
