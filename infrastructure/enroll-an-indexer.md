---
description: "Enroll an Indexer for Atlas or Forecast: choose the owning product, run the join command on the host, and wait until the Indexer connects."
tags: [Platform, Infrastructure, Indexers, Enrollment]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Enroll an Indexer

An Indexer stores and searches the Indexes of the product that owns it: Atlas Indexers hold security Telemetry, Security Events and detections, Forecast Indexers hold intelligence sources, observations and activity. **Add Indexer** prepares a one-time token and a join command, and the Indexer exists only once the host connects with that token.

## Before you begin

- A License for the owning product, Atlas or Forecast. See [Licensing states](../concepts/licensing-states.md).
- A published Indexer package for the host's operating system. See [Publish installer artifacts](publish-installers.md).
- Root or Administrator access to the host, and a network path from the host to the Control Plane. See [How enrollment works](../concepts/how-enrollment-works.md).

## Choose the owning product

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-indexer-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-indexer-menu.webp" alt="The Add Indexer menu asking which product will own the Indexer: Atlas Indexer or Forecast Indexer"></picture><figcaption><p>Choose the owning product</p></figcaption></figure>

Open **Infrastructure**, **Indexers** and select **Add Indexer**. Under **Which product will own it?**:

1. **Atlas Indexer**: for security Telemetry, Security Events and detections.
2. **Forecast Indexer**: for intelligence sources, observations and activity.

When only one product is licensed, the button names it, for example **Add Atlas Indexer**, and opens the sheet at once. The owner is fixed from the Indexer's first connection and cannot change later.

## Run the join command and wait

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-indexer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-indexer.webp" alt="The Add Atlas Indexer sheet with the operating system, package and version, the join command to copy and the wait for the Indexer to connect"></picture><figcaption><p>Add an Atlas Indexer</p></figcaption></figure>

The sheet creates the token as soon as it opens: one use, valid for one hour.

1. **Operating system**: Linux or Windows.
2. **Package**: the package format, such as a DEB package, a tar.gz archive, a ZIP archive or the MSI installer.
3. **Version**: the published version and architecture. The sheet starts at the newest one.
4. **Copy command**: copies the join command. Run it on the host in a root shell on Linux, or in PowerShell as Administrator on Windows.
5. **Waiting for Indexer to connect…**: the sheet checks every few seconds until the host connects.

For the MSI installer the sheet shows no command: open the downloaded MSI on the host and complete its enrollment page with the values the sheet shows. Keep the sheet open while it installs.

When the Indexer connects, the sheet shows **Indexer connected!** and says it is registered as an Indexer of the product and visible in the Indexers list. Select **Done**.

{% hint style="info" %}
Closing the sheet before the Indexer connects deletes the unused token. Open **Add Indexer** again for a new one.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Indexers** | `indexers:read` |
| Add an Indexer | `indexers:enroll` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "No installed, licensed product can own an Indexer on this installation." | Neither Atlas nor Forecast is installed and licensed. | Check the License. See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md). |
| "Licensing status is unavailable, so no product can be chosen for a new Indexer." | The Console could not read the License state. | Try again in a moment. |
| "Publish an Indexer package first." | No Indexer package is published. | Publish one under **Software**, in Platform administration. See [Publish installer artifacts](publish-installers.md). |
| **Add Indexer** cannot be selected | You lack the permission to add Indexers. The tooltip says so. | Ask an administrator. |
| **Enrollment needs attention** | The token expired, was revoked or was refused. | Select **New token** and run the new command. See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md). |

## Next steps

- [Manage an Indexer](manage-an-indexer.md)
- [Publish an Indexer Policy](publish-an-indexer-policy.md)
- [Manage install and uninstall tokens](manage-tokens.md)
