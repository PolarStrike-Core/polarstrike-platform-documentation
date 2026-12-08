---
description: "Publish the signed Node and Indexer packages that Add Node and Add Indexer hand out, see which Control Plane instances hold a copy, and withdraw a release you no longer want served."
tags: [Platform, Infrastructure, Releases]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Publish installer artifacts

Add Node and Add Indexer only offer packages that the Control Plane serves and whose publisher signature it verified. **Software** lists those packages and publishes new ones. Until one is published, it reads **No releases published**, and Add Node and Add Indexer have nothing to hand out.

| You want to | Read |
| --- | --- |
| See which packages are served | [Find a published package](#find-a-published-package) |
| Add a package from a PolarStrike release | [Publish a package](#publish-a-package) |
| Check that every Control Plane instance holds it | [Check package copies](#check-package-copies) |
| Stop serving a package | [Withdraw a package](#withdraw-a-package) |

## Before you begin

- Platform administration selected in the scope menu: **Software** opens only there. See [Realms and scopes](../concepts/realms-and-scopes.md).
- The package file from your PolarStrike release, with the publisher manifest and the publisher signature that come with it.

## Find a published package

<figure><picture><source srcset="../.gitbook/assets/platform-ops-software-installers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-software-installers.webp" alt="Software listing the published Node and Indexer packages with their version, target, channel, format, size, status and publication time, and the row menu of one package"></picture><figcaption><p>Published installers</p></figcaption></figure>

Each row shows the **Component**, **Version**, **Target** system and architecture, **Channel**, **Format**, **Size** and when it was **Published**.

1. **Publish release**: adds a package. See [Publish a package](#publish-a-package).
2. **Status**: **Verified** when the Control Plane checked the publisher signature. A package shown as **Unverified | unavailable** is never offered to Add Node or Add Indexer.
3. **View package distribution**, in the menu that opens when you select a package: shows which Control Plane instances hold a copy. See [Check package copies](#check-package-copies).
4. **Yank**, in the same menu: stops serving the package. See [Withdraw a package](#withdraw-a-package).

The menu of a Control Plane package also holds **Install on a new host**, which prepares the command that installs a new Control Plane instance from it.

## Publish a package

<figure><picture><source srcset="../.gitbook/assets/platform-ops-software-publish-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-software-publish.webp" alt="The Publish an installer sheet with the artifact file, the publisher manifest and signature, the component, version, target, channel and format, and the Publish release button"></picture><figcaption><p>Publish an installer</p></figcaption></figure>

1. **Artifact file**: the package itself, up to 1 GiB.
2. **Publisher manifest (.json)**: the manifest that came with the package, unchanged.
3. **Publisher signature (.sig)**: the signature that came with it.
4. **Component**: the component name written in the manifest, for example `node-suite`. Enter the **Version** the package carries beside it.
5. **Format**: the package format. Check **OS**, **Arch** and **Channel** too, and add **Notes (optional)** if you want.
6. **Publish release**: uploads the package. The Control Plane checks the signature against the manifest before it serves the package.

| Operating system | Formats |
| --- | --- |
| Windows | MSI installer, ZIP archive |
| Linux | DEB package, RPM package, tar.gz archive |

Publish each format for every architecture your hosts use. Add Node and Add Indexer only offer a format that is published, verified and not withdrawn.

{% hint style="info" %}
When the Control Plane can download from your PolarStrike Cloud organization, it finds new versions and copies their packages by itself. The **Release source** tab shows how its last download went.
{% endhint %}

## Check package copies

Select **Package distribution** on a row. The sheet lists each Control Plane instance, its **Copy state**, the **Retained bytes**, and when the copy was **Last verified**. Every instance needs a copy, so that a host can download the package from whichever instance answers. A copy can show **Partial download**, **Verification expired** or **Copy failed** until the instance retries.

## Withdraw a package

Select **Yank** on the row and confirm. The Control Plane stops serving that package, and hosts can no longer download it. The file stays on disk for audit, and the same component and version can never be published again: publish a new version to replace it. Hosts that already installed it keep running.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Software** | `updates:read` |
| See published packages | `releases:read` |
| Publish or withdraw a package | `releases:manage` |
| See package copies | `control_plane:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The package shows **Unverified \| unavailable** | The signature does not match the manifest, or the Control Plane has no trusted publisher key. | Publish the package again with its own manifest and signature, unchanged. |
| "Choose the original publisher manifest JSON." | The manifest is missing, empty or larger than 1 MiB. | Choose the manifest that came with the package. |
| "Choose a non-empty signature file no larger than 8 KiB." | The signature file is missing or is not a signature. | Choose the signature that came with the package. |
| Add Node or Add Indexer says to publish a package first | No verified package of that component is published. | Publish one here. |

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Enroll an Indexer](enroll-an-indexer.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
