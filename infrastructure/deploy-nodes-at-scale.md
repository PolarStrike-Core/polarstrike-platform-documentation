---
description: "Enroll hundreds or thousands of hosts as Nodes with one install token: set the Node count, lifetime and allowed networks in Add Node, then deploy with Intune, Configuration Manager, Group Policy, an RMM tool, Ansible, cloud-init, SSH or Kubernetes."
tags: [Platform, Infrastructure, Nodes, Enrollment, Deployment]
publishedAt: "2026-12-11"
updatedAt: "2026-12-11"
---

# Deploy Nodes at scale

**Many hosts** in **Add Node** makes one install token for many hosts. You set how many Nodes it enrolls, how long it lives and, if you want, the networks the hosts enroll from. Your deployment tool runs the same command on every host, and each host still enrolls as its own Node with its own identity certificate. A Node exists only once its host connects, exactly as for one host.

| You want to | Read |
| --- | --- |
| Make the token | [Create a token for many hosts](#create-a-token-for-many-hosts) |
| Run it from your tools | [Deploy with your tools](#deploy-with-your-tools) |
| Limit what a leaked token can do | [Keep the token safe](#keep-the-token-safe) |
| Follow the rollout | [Follow the rollout](#follow-the-rollout) |

## Before you begin

- A published Node Policy whose roles all belong to licensed products. Every host the token enrolls runs this policy. See [Create and publish a Node Policy](publish-a-node-policy.md).
- A published Node package for the hosts' operating system. See [Publish installer artifacts](publish-installers.md).
- A License with room for the Nodes you add. A host over the limit is refused and the others carry on. See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md).
- A network path from every host to the Control Plane's enrollment address. See [How enrollment works](../concepts/how-enrollment-works.md).

## Create a token for many hosts

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-node-many-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-node-many.webp" alt="The Add Node sheet with Many hosts chosen, a count of 250 Nodes, a 30-day lifetime, one allowed network and the Generate enrollment token button"></picture><figcaption><p>Add Node: many hosts</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select **Add Node**. Choose the **Node policy** and, if you want, the **Node group** as for one host. See [Enroll a Node](enroll-a-node.md).

1. **Hosts**: choose **Many hosts**.
2. **Nodes this token enrolls**: the number of hosts you deploy to. Each host that enrolls takes one use. Allow for hosts you expect to add while the token lives, such as new cluster hosts or new instances of a scale set.
3. **Token lifetime**: 1, 7, 30, 90 or 365 days. A host that starts after the token ended needs a new token.
4. **Allowed networks (optional)**: one address or CIDR range per line, such as `10.20.0.0/16` or `2001:db8::/32`. A host enrolling from anywhere else is refused before it can take a use. Leave it empty to allow any address.
5. **Generate enrollment token**: creates the token once the fields are final. The sheet does not create it by itself in this mode.

While the token is live, these fields are fixed: changing them would make a second token while the first stays valid. To change them, revoke the token on **Install Tokens** and generate a new one.

{% hint style="warning" %}
Closing the sheet does not withdraw a **Many hosts** token. It stays valid until it expires, enrolls its last Node or you revoke it on **Install Tokens**. Revoke it as soon as the rollout is done. See [Manage install and uninstall tokens](manage-tokens.md).
{% endhint %}

## Deploy with your tools

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-node-many-deploy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-node-many-deploy.webp" alt="The lower part of the Add Node sheet for many hosts: the deployment guides for each tool with the command to copy, and the count of Nodes enrolled so far"></picture><figcaption><p>Add Node: deployment guides and progress</p></figcaption></figure>

1. **Deployment guides**: one entry per tool for the operating system and package you chose. Change **Operating system** or **Package** above to see the others. Changing them does not create a new token.
2. **Copy command**: copies the guide's command, filled in with this Control Plane's addresses, the token, the policy and the roles.
3. **Nodes enrolled**: the count of Nodes the token enrolled, out of its total, and how many of them are active.
4. **Close**: closes the sheet. The token stays valid.

The token itself sits under **Show enrollment token**, above the guides, and shows only while the sheet is open. Every guide's command already includes it. Each guide runs the same installation the one-host command runs: it downloads the package this Control Plane serves, checks its fingerprint and enrolls the host. A host that already has the installation folder is skipped, so running a guide again does no harm. When the Control Plane uses its own certificate authority, the sheet offers **Download this Control Plane's CA certificate**: put that file on each host, or in the deployment package, first.

### Windows: Intune, Configuration Manager, Group Policy (MSI)

With the **MSI installer** package, the guide is a silent `msiexec` command with the same properties the installer's Enrollment page collects: `CONTROLPLANEHOST`, `CONTROLPLANEPORT`, `MACHINEHOST`, `MACHINEPORT`, `ENROLLMENTTOKEN`, `NODEROLES` and `NODEPOLICY`, and `BOOTSTRAPCABUNDLEFILE` when the CA file is needed.

- **Intune**: add the MSI as a line-of-business app and put everything after the file name in its command-line arguments, or wrap it as a Win32 app with the whole command.
- **Configuration Manager**: use the command as the deployment type's installation program.
- **Group Policy**: run the command from a computer startup script. Group Policy software installation cannot pass these properties.

An installed Node keeps its enrollment, so the command changes nothing on a host that already runs it. The MSI keeps the token out of its log.

### Windows: Intune scripts, Configuration Manager, RMM tools, Group Policy (ZIP)

With the **ZIP archive** package, the guide is a PowerShell script that installs and enrolls once per host. Run it with system rights:

- **Intune**: **Devices**, **Scripts**, as a Windows PowerShell script in 64-bit PowerShell.
- **Configuration Manager**: under **Scripts**, run on a collection.
- **RMM tools**: as SYSTEM on the target group.
- **Group Policy**: as a computer startup script.

### Linux: Ansible

The guide is a play for the inventory group `polarstrike_nodes`. Save it as `polarstrike-node.yml` and run `ansible-playbook -i <inventory> polarstrike-node.yml`. `no_log` keeps the token out of Ansible's output, and hosts that already have the installation folder are skipped.

### Linux: cloud instances (cloud-init)

The guide is `#cloud-config` user data that enrolls each new instance on its first boot. Put it in the launch template, scale set or instance group. User data stays readable through the instance metadata service, so name the instance networks under **Allowed networks** and keep the lifetime short.

### Linux: SSH

For a few hosts, the guide saves the installation as `install-node.sh` and runs it on each host listed in `hosts.txt`, one at a time, then deletes the file. Each host needs `sudo` without a password, or connect as root and drop `sudo`. For hundreds of hosts, use Ansible or your configuration management tool.

### Kubernetes

Offered when the policy includes the collector role. The guide puts the token in the Secret `polarstrike-node-enrollment` and installs the collector DaemonSet chart with `existingEnrollmentSecret`, so every cluster host enrolls as its own Node from that one Secret. Build the Node image from the Linux release as the packaging kit's Kubernetes README describes. The token must admit at least as many Nodes as the cluster has hosts.

### Golden images and VDI

Do not install or enroll the Node in an image: a Node captured in an image gives every clone the same identity. Run the environment's command from first-boot provisioning instead, such as cloud-init, Intune or Autopilot, a startup script or your RMM tool. Non-persistent VDI desktops reset at each sign-in and would enroll again every time, so install the Node on the hosts that persist.

## Keep the token safe

Anyone who can read the deployment, such as an Intune assignment, a playbook or user data, can enroll Nodes until the token ends. Limit what that is worth:

| Control | What it does |
| --- | --- |
| **Nodes this token enrolls** | Caps the Nodes the token can ever add. Set it to the hosts you deploy to. |
| **Token lifetime** | Ends the token after the rollout window. |
| **Allowed networks** | Refuses hosts outside your networks before they take a use. |
| **Revoke** on **Install Tokens** | Ends the token at once. Nodes it already enrolled keep their identities. |
| **Allow new Nodes** in Frontier **Settings** | Refuses every install token while it is off. |

The token only enrolls: each Node then proves who it is with its own certificate, and revoking one Node does not affect the others.

## Follow the rollout

While the sheet is open it counts the Nodes the token enrolled. When every use has enrolled, it shows **Nodes enrolled!**. After you close it, follow the rollout on the **Nodes** list, which shows each Node as it connects, and on **Install Tokens**, whose **Uses** column counts the hosts the token admitted.

## Who can do what

| You want to | Permission |
| --- | --- |
| Create a token for many hosts | `nodes:manage` |
| Revoke it | `nodes:manage` |
| See the Nodes it enrolled | `nodes:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Generate enrollment token** cannot be selected | A field is not valid, or you lack `nodes:manage`. The tooltip says which. | Fix the field, or ask an administrator. |
| A host's installation stops with a refused enrollment | The token expired, was revoked or is used up, or the host enrolls from outside **Allowed networks**. The host is not told which. | Check the host's address against the networks you set, and the token on **Install Tokens**. Running the same command again retries the host's attempt; a command with a new token replaces it. |
| "A host was refused:" with a License message | The License's Node limit is reached. | Extend the License or free Nodes, then run the command on the refused hosts again. |
| "This token expired." with the enrolled count | The rollout outlived the token. | Select **New token** and deploy it to the hosts that are missing. |
| Two hosts show as one Node | They were cloned from an image with an enrolled Node. | Revoke the Node, remove the Node from the image, and enroll each host on first boot. |

See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md) for every state the sheet shows.

## Next steps

- [Manage install and uninstall tokens](manage-tokens.md)
- [Manage a Node](manage-a-node.md)
- [Group Nodes](group-nodes.md)
