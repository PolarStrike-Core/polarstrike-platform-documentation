---
description: "Read the Control Plane instances of a deployment, add a replica that shares the deployment database, and manage which instance leads."
tags: [Platform, Infrastructure, High availability]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Add a Control Plane replica

**Administration**, **High Availability** lists the Control Plane instances of the deployment. Every instance shares the deployment database, and one of them, the leader, is chosen by election. A replica keeps the platform answering when an instance stops.

| You want to | Read |
| --- | --- |
| See every instance and which one leads | [Read the cluster](#read-the-cluster) |
| Add an instance | [Generate the join material](#generate-the-join-material) |
| Finish the join on the new host | [Join the replica](#join-the-replica) |
| Change which instance leads | [Manage leadership](#manage-leadership) |

## Before you begin

- **High Availability** opens in Platform administration. See [Realms and scopes](../concepts/realms-and-scopes.md).
- A License that includes high availability. See [Licensing states](../concepts/licensing-states.md).
- A host for the replica that reaches the deployment database, and a published, verified Control Plane package. See [Publish installer artifacts](publish-installers.md).

## Read the cluster

<figure><picture><source srcset="../.gitbook/assets/platform-ops-ha-instances-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-ha-instances.webp" alt="The Cluster instances tab of High Availability with the leader instance, its type, public URL, component address, status, join state, priority, version and heartbeat, and the Add replica button"></picture><figcaption><p>Control Plane instances</p></figcaption></figure>

The **Cluster instances** tab shows each instance with **Leader** beside the one that leads, its **Instance type**, its **Public URL** and the **Component mTLS** address that Nodes and Indexers use.

1. **Installation hosts**: the hosts where Control Plane and other components are installed, with their health and resource use.
2. **Status**: whether the instance is running. **Join** beside it reads **Attested** once the instance joined with its token, **Awaiting enrollment** before that, or **Token rejected**.
3. **Priority**: its weight in the leader election. A higher priority wins.
4. **Add replica**: adds an instance. See [Generate the join material](#generate-the-join-material).

**Heartbeat** shows when each instance last reported. **Heartbeat overdue** means it stopped reporting.

## Generate the join material

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-replica-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-replica.webp" alt="The Add Control Plane Replica sheet with the instance name, the public base URL, the component mTLS address and the Generate join material button"></picture><figcaption><p>Add a Control Plane replica</p></figcaption></figure>

Select **Add replica**. The sheet **Add Control Plane Replica** opens.

1. **Instance name**: the replica's identity, written into its configuration, for example `polarstrike-cp-02`.
2. **Public base URL**: optional. The address of its Console and API. Left empty, it defaults to the instance name on port 8090.
3. **Component mTLS address**: the HTTPS address, with its port, where Nodes and Indexers reach this replica. The network must route it.
4. **Generate join material**: creates the one-time **Join token** and the configuration.

The sheet then shows the **Join token**, the **Configuration for the new instance**, the **Steps**, and the **Signed package installation** commands for Windows and Linux. The token is shown once and works once, until the time the sheet shows. Copy it before you close the sheet.

## Join the replica

Follow the **Steps** on the replica host. The sheet shows **Waiting for the replica to join…**, then **Replica admitted** and **Replica enrollment confirmed** with the address the replica advertises. Select **Done**.

{% hint style="warning" %}
Closing the sheet does not withdraw the token. If you will not use it, select **Cancel enrollment** before you close the sheet.
{% endhint %}

## Manage leadership

Each instance row holds:

| Action | What it does |
| --- | --- |
| **Edit replica** | Changes the instance's election priority. |
| **Promote to leader** | Asks for leadership to move to this instance. It is done only when the instance takes the lead. A failed transfer is reported and the usual election resumes. |
| **Disable** | Takes the replica out of the election. **Enable participation** brings it back. |

While a leadership transfer runs, a banner shows its state and **Cancel transfer**.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **High Availability** | `control_plane:read` |
| Add, change, promote or disable an instance | `control_plane:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Token rejected** in the **Join** column | The replica joined with a token that expired, was used or was withdrawn. | Generate new join material and run the steps again. |
| **Heartbeat overdue** | The instance stopped reporting. | Check that the replica's service runs and reaches the database. |
| "No leader was confirmed in the latest observation." | The election has no winner yet. | Wait a moment and refresh. If it stays, check every instance's heartbeat. |
| "Topology is historical. Current leadership and health are unknown; refresh before changing this deployment." | The page shows an older reading. | Refresh the page before you change anything. |

## Next steps

- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Change Control Plane configuration](../administration/change-configuration.md)
- [Licensing states](../concepts/licensing-states.md)
