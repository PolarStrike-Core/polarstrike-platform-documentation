---
description: "Activate or renew the License of a Control Plane with a request file and a response file from PolarStrike Cloud, read what it grants, and move it to another host."
tags: [Platform, Administration, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Import a License

**Administration**, **Licensing** shows what the deployment may run, how much licensed capacity it uses, and the signed documents that grant it. A License is applied in one way only: export a request file here, upload it in PolarStrike Cloud, and import the response file Cloud returns. The License is bound to this host and shared by every tenant.

| You want to | Read |
| --- | --- |
| See the License and what it grants | [Read the License](#read-the-license) |
| Activate a new License, or renew one | [Export a request file](#export-a-request-file) |
| Apply what Cloud returned | [Import the response file](#import-the-response-file) |
| Run the License on another host | [Move the License to another host](#move-the-license-to-another-host) |

## Before you begin

- **Licensing** opens in Platform administration. See [Realms and scopes](../concepts/realms-and-scopes.md).
- Access to your organization in PolarStrike Cloud, where the License is held.

## Read the License

<figure><picture><source srcset="../.gitbook/assets/platform-ops-licensing-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-licensing.webp" alt="The Licensing page with the License term, the host it is bound to and its signer, the More actions menu, and the Catalog, Capacity, Documents, Enforcement and Usage reporting tabs"></picture><figcaption><p>Licensing</p></figcaption></figure>

The header shows who the License is issued to and its term.

1. **More actions**: exports a request file, imports a response file, and the other License actions. See [Export a request file](#export-a-request-file).
2. **Bound to**: the host the License runs on. **Signed by** shows the key that signed it, and **Moves to another host** how many moves are left.
3. **Catalog**: the first of five tabs. The table below says what each one holds.

| Tab | What it holds |
| --- | --- |
| **Catalog** | Each product with its state, edition, expiry, capabilities and meters. Select a product for the capabilities it is granted. |
| **Capacity** | Each meter against its licensed limit, the days it passed the limit, and what passing it does. |
| **Documents** | Each signed document with whom it is issued to, its verdict and dates, and the trusted signing keys. |
| **Enforcement** | What is held back now because a limit was passed, or is about to be. |
| **Usage reporting** | The usage reports for PolarStrike Cloud. |

Passing a meter's limit blocks new resources of that product. Collection, retention, recovery and inline protection keep running. See [Licensing states](../concepts/licensing-states.md).

## Export a request file

<figure><picture><source srcset="../.gitbook/assets/platform-ops-license-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-license-menu.webp" alt="The More actions menu of Licensing with Export request, Import response, Move to another host and Apply revocation list"></picture><figcaption><p>License actions</p></figcaption></figure>

Select **More actions**. When the page needs a request, for example before the first License, **Export request** is a button of its own.

1. **Export request**: creates the request file. See below.
2. **Import response**: applies the response file. It can only be selected after a request was exported. See [Import the response file](#import-the-response-file).
3. **Move to another host**: starts moving the License. See [Move the License to another host](#move-the-license-to-another-host).
4. **Apply revocation list**: applies a signed revocation list that removes the grants of the Licenses it names.

<figure><picture><source srcset="../.gitbook/assets/platform-ops-license-export-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-license-export.webp" alt="The Export request sheet with the choice between Activation and Renewal and the Export and download button"></picture><figcaption><p>Export a request file</p></figcaption></figure>

1. **Activation**: the first activation of this installation. It binds the License to this host.
2. **Renewal (reconciliation)**: newer terms, limits, signing keys and revocations for an installation that is already activated.
3. **Export and download**: downloads the request file. The sheet then reads **Request exported**, and **Download again** fetches the same file.

The request file is signed by this installation and holds no secret. In PolarStrike Cloud, open **Licenses**, then the License, then **Upload request file**, and upload the file unchanged. Cloud returns a response file.

## Import the response file

1. Select **Import response**, in **More actions** or under **Pending request**.
2. Select **Choose response file** and choose the file from Cloud. The sheet verifies its signatures and compares it with this installation.
3. Read **What this response changes**: the License, the signing keys and the revocation list it brings.
4. Select **Apply**.

A response answers one pending request and is applied once. When nothing is newer, applying it only records the request as answered.

## Move the License to another host

1. In **More actions**, select **Move to another host**.
2. Read the sheet and select **Start the move**. A move file downloads.
3. In PolarStrike Cloud, upload the move file on the License's **Host and moves** tab.
4. On the new host, export an activation request, upload it in Cloud, and import the response there within 60 minutes.

The License keeps working on this host for 60 minutes after you start. After that it stops here, unless the move is undone in Cloud and its response is imported here.

{% hint style="warning" %}
Apply only a revocation list issued for your organization. It removes the grants of every License it names.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Licensing** | `licenses:read` |
| Export, import, move or revoke | `licenses:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Import response** cannot be selected | No request is waiting for an answer. | Export a request first, then import the response to it. |
| "The response must verify before it can be applied." | The file is not the response to this installation's request, or it was changed. | Upload the request file unchanged in Cloud and import the file Cloud returns. |
| "This file is larger than any response PolarStrike Cloud returns." | The chosen file is not a response file. | Choose the response file from Cloud. |
| **Installation binding mismatch** under **Enforcement** | The signed documents were issued for another installation. | Export an activation request from this host and import its response. |
| "Requires platform licenses:manage permission." | You can read the License but not change it. | Ask a platform administrator. |

## Next steps

- [Licensing states](../concepts/licensing-states.md)
- [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md)
- [Enroll a Node](../infrastructure/enroll-a-node.md)
