---
description: "Understand how a Node or an Indexer joins the Control Plane with a one-time token and becomes a record only when it connects."
tags: [Platform, Enrollment, Nodes, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# How enrollment works

Enrollment turns a host into a Node or an Indexer that the Control Plane trusts. The Console never creates the record in advance. The record exists only after the host connects with a one-time token and sends its first authenticated heartbeat.

<figure><picture><source srcset="../.gitbook/assets/platform-enrollment-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-enrollment.svg" alt="Sequence between the Add Node sheet, the Control Plane and the host: the sheet sends the policy and installer choice, the Control Plane issues a one-time token, you run the join command on the host, the host enrolls, receives its identity certificate and Node Policy, and sends a heartbeat that the sheet confirms."></picture><figcaption><p>A Node enrollment, from the Add Node sheet to the first heartbeat.</p></figcaption></figure>

## The token

The Add Node and Add Indexer sheets issue the token automatically once the choices that bind it are made:

| Property | Node | Indexer |
| --- | --- | --- |
| Bound to | The Node Policy, its roles, the Node group and the initial upstream URL | The owning product, Atlas or Forecast |
| Lifetime | 1 hour | 1 hour |
| Uses | 1 | 1 |
| On close before the host connects | Revoked | Deleted |

Changing a bound choice issues a new token. The sheet shows the raw token once, inside the join command and under **Show enrollment token**. The Console never stores it in the browser, and clears it when the sheet closes.

## The join command

The sheet builds a join command for the chosen operating system and installer format:

- On Linux it runs in a root shell. It downloads the installer that the Control Plane authorizes, checks its SHA-256 digest, and passes the token on standard input.
- On Windows it runs in PowerShell as Administrator. A changed installer stops it with "Installer changed. Copy a fresh command."
- With the Windows MSI format, the sheet shows the values to enter on the installer's enrollment page instead: **Control Plane host**, **HTTPS port**, **Machine host**, **Machine HTTPS port**, **Enrollment token** and **Node roles**.

## Identity and heartbeat

The host enrolls with the token and receives an identity certificate from the Control Plane. From then on it authenticates with mutual TLS. A Node fetches its resolved Node Policy, renders its managed `polarstrike-node.toml` and reports its state on every heartbeat. An Indexer fetches its Indexer Policy and renders `polarstrike-indexer.toml`.

While it waits, the sheet checks the token status every 3 seconds and shows **Waiting for Node to connect…** or **Waiting for Indexer to connect…**. It reports success only when the Control Plane confirms both the issued identity and an authenticated heartbeat.

## Licensed capacity

A license can limit the number of enrolled Nodes and Indexers. Over the limit, the next enrollment is refused with `LICENSE_CAPACITY_EXHAUSTED`, and the sheet shows the refusal under **Enrollment needs attention**. See [Licensing states](licensing-states.md).

## After enrollment

| Event | What happens |
| --- | --- |
| Certificate renewal | The Node renews its identity automatically. **Renewal overdue** marks a late renewal. |
| **Rotate identity** | Queues a new identity for the Node. |
| **Revoke access** | Ends Control Plane access. The host keeps running and must enroll again with a new token to reconnect. |
| Uninstall under Tamper Protection | Needs an uninstall token. See [Manage install and uninstall tokens](../infrastructure/manage-tokens.md). |

## Related

- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Enroll an Indexer](../infrastructure/enroll-an-indexer.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
