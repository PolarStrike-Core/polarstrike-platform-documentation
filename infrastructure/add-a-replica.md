---
description: "Add a Control Plane replica that shares the deployment database, follow its join, and manage leader election."
tags: [Platform, Infrastructure, High availability]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Add a Control Plane replica

**Management** > **High Availability** shows the deployment topology and the Control Plane instances that share this deployment's database. A replica joins by sharing the database. One instance is the leader, chosen by election.

## Before you begin

- `control_plane:read` to open **High Availability**, and `control_plane:manage` to add or change replicas. See [Permissions](../reference/permissions.md).
- A license that includes the high availability feature. See [Licensing states](../concepts/licensing-states.md).
- A host for the replica that reaches the deployment database, with the Control Plane release installed or ready to install. See [Download a release](https://polarstrike.com/docs/platform/deployment/downloads) on the PolarStrike website.

## Generate the join material

1. Open **Management** > **High Availability**.
2. Select **Add replica**. The sheet **Add Control Plane Replica** opens.
3. Enter **Instance name**, for example `polarstrike-cp-02`, an optional **Public base URL (optional)**, and the **Component mTLS address** (HTTPS).
4. Select **Generate join material**.

The sheet shows the one-time **Join token**, valid for 1 hour, the **Configuration for the new instance**, the **Steps** and the signed package installation commands for Windows and Linux.

## Join the replica

Follow the **Steps** on the replica host. The sheet shows **Waiting for the replica to join…**, then **Replica admitted** and **Replica enrollment confirmed**.

{% hint style="info" %}
Closing the sheet does not withdraw the token. Select **Cancel enrollment** to withdraw it.
{% endhint %}

## Read the cluster

The tiles show the **Active leader**, the **Cluster instances** online and the **Enrolled instances**. Each row shows the **Instance type** (`primary` or `replica`), **Status**, **Join** (**Attested**, **Token rejected** or **Awaiting enrollment**), **Priority**, **Version** and **Heartbeat**.

| Action | Effect |
| --- | --- |
| **Edit** | Changes the election priority. |
| **Promote to leader** | Requests a leadership transfer. It is complete only when the instance acquires leadership. |
| **Disable** | Removes the replica from the HA set. It stops taking part in leader election. **Enable participation** restores it. |

A transfer shows a banner with its state and epoch, and a **Cancel transfer** button.

## Errors

| Code | Meaning |
| --- | --- |
| `CONTROL_PLANE_TOPOLOGY_001` | The topology change is not valid. |
| `CONTROL_PLANE_NODE_404` | The instance does not exist. |
| `CONTROL_PLANE_DISCOVERY_UNAVAILABLE` | The instances could not be discovered. |
| `DEPLOYMENT_ROLE_DISABLED` | This deployment role is disabled. |

## Next steps

- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Change Control Plane configuration](../administration/change-configuration.md)
- [Licensing states](../concepts/licensing-states.md)
