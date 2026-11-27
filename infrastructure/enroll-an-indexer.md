---
description: "Enroll an Indexer for Atlas or Forecast with a one-time token and confirm that it connects."
tags: [Platform, Infrastructure, Indexers, Enrollment]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Enroll an Indexer

An Indexer stores and searches the Indexes of the product that owns it. Atlas Indexers hold security Telemetry, events and detections. Forecast Indexers hold intelligence sources, observations and activity. The owner is chosen at enrollment and cannot change.

## Before you begin

- `indexers:read` to open **Indexers**, and `indexers:manage` to add one. See [Permissions](../reference/permissions.md).
- A license for the owning product, Atlas or Forecast, with Indexer capacity left. See [Licensing states](../concepts/licensing-states.md).
- A published, verified Indexer release in the format you will install. See [Publish installer artifacts](publish-installers.md).
- Administrator access to the Indexer host, and a network path from the host to the Control Plane. See [How enrollment works](../concepts/how-enrollment-works.md).

## Start the enrollment

1. Open **Infrastructure** > **Indexers**.
2. Select **Add Indexer**. With one licensed owner the button reads **Add Atlas Indexer** or **Add Forecast Indexer**. With both, choose **Atlas Indexer** or **Forecast Indexer** under **Which product will own it?**
3. In **Add {Product} Indexer**, choose the **Operating system** and the **Installer format**.
4. Choose the **Indexer version**.

The sheet shows **Creating enrollment token…**, then the join command.

## Install on the host

{% tabs %}
{% tab title="Linux" %}
Copy the command with **Copy command** and run it in a root shell on the Indexer host.
{% endtab %}
{% tab title="Windows" %}
For a ZIP archive, copy the command with **Copy command** and run it in PowerShell as Administrator. For the MSI installer, open the downloaded MSI on the target host and complete its enrollment page with the values the sheet shows.
{% endtab %}
{% endtabs %}

## Confirm the connection

The sheet shows **Waiting for Indexer to connect…** and checks the status every 3 seconds. When the Indexer connects, it shows **Indexer connected!** with "It is now registered as a {Product} Indexer and visible in the Indexers list." Select **Done**.

{% hint style="info" %}
Closing the sheet before the Indexer connects deletes the unused token. Start a new enrollment to get a new token.
{% endhint %}

<figure><picture><source srcset="../.gitbook/assets/platform-indexers-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-indexers.png" alt="The Indexers list with the Atlas and Forecast Indexers of the realm, their status, storage, Indexes held and last heartbeat"></picture><figcaption><p>The Indexers list after enrollment.</p></figcaption></figure>

## Errors

| Message or code | Meaning |
| --- | --- |
| "The licence's Indexer limit is reached, so this Indexer was not enrolled." (`LICENSE_CAPACITY_EXHAUSTED`) | Raise the Indexer limit in the license or retire an Indexer, then generate a new join command. |
| **No installed, licensed product can own an Indexer on this installation.** | Neither Atlas nor Forecast is installed and licensed. |
| **Licensing status is unavailable, so no product can be chosen for a new Indexer.** | Retry when the license state is available. |
| `INDEXER_ENROLLMENT_*` | The enrollment request was refused. See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md). |

## Next steps

- [Manage an Indexer](manage-an-indexer.md)
- [Publish an Indexer Policy](publish-an-indexer-policy.md)
- [Create and publish a Node Policy](publish-a-node-policy.md)
