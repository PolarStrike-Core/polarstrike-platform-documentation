---
description: "Understand how a Node or an Indexer joins the Control Plane with a one-time token, and why its record exists only once it connects."
tags: [Platform, Enrollment, Nodes, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# How enrollment works

Enrollment turns a host into a Node or an Indexer that the Control Plane trusts. The Console never creates the record in advance: the record appears only when the host connects with its one-time token and sends its first heartbeat. So a list of Nodes or Indexers never holds a host that has not really joined.

1. **Open the sheet.** Select **Add Node** on **Infrastructure**, **Nodes**, or **Add Indexer** on **Infrastructure**, **Indexers**, and make the choices the sheet asks for.
2. **Token issued.** The sheet creates a one-time token as soon as those choices are made. Change one of them and it creates a new token.
3. **Run the command.** Copy the join command the sheet shows and run it on the host.
4. **Host enrolls.** The host trades the token for its own identity certificate. From then on it proves who it is with that certificate, not with the token.
5. **First heartbeat.** The host reports in. The sheet confirms the connection and the Node or Indexer appears in its list.

## The one-time token

| | Node | Indexer |
| --- | --- | --- |
| What it is bound to | The Node Policy, its roles, the Node group and the first address the Node connects to | The product that will own the Indexer: Atlas or Forecast |
| How long it lives | 1 hour | 1 hour |
| How many times it works | Once | Once |
| If you close the sheet before the host connects | The token is withdrawn | The token is withdrawn |

The sheet shows the token once, inside the join command. The Console never keeps it in the browser and forgets it when the sheet closes. To enroll another host, open the sheet again for a new token.

## The join command

The sheet writes the command for the operating system and installer you choose:

- **Linux:** run it in a root shell. It downloads the installer the Control Plane allows, checks that the file is the expected one, and passes the token without writing it to disk.
- **Windows:** run it in PowerShell as Administrator. If the installer has changed since the command was written, it stops and asks you to copy a fresh command.
- **Windows installer (MSI):** the sheet lists the values to type on the installer's enrollment page instead of a command.

While it waits, the sheet reads **Waiting for Node to connect…** or **Waiting for Indexer to connect…**. It reports success only when the Control Plane has seen both the new identity and a heartbeat made with it.

## After enrollment

| What happens | What it means |
| --- | --- |
| The identity is renewed | The Node renews its certificate by itself before it expires. **Renewal overdue** marks one that is late. |
| **Rotate identity** | Gives the Node a new identity. |
| **Revoke access** | Ends the host's access to the Control Plane. The host keeps running and has to enroll again, with a new token, to come back. |
| Uninstall under Tamper Protection | Needs an uninstall token. See [Manage install and uninstall tokens](../infrastructure/manage-tokens.md). |

## Next steps

- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Enroll an Indexer](../infrastructure/enroll-an-indexer.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
