---
description: "Use the controls every Console table shares: search, filters, sorting, columns, density, saved views, paging, selection and export."
tags: [Platform, Reference, Console]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Data tables

Most Console lists use the same table. Its controls work the same way on every page.

## Search and filters

The toolbar holds a search box, with **Clear search**, and the page's filters. A filter button shows its label and **All** or the number of selected options.

| Filter control | Behavior |
| --- | --- |
| Option checklist | Changes apply immediately. **Show all** restores every option. |
| Last option | At least one option stays selected. Choose another first, or use **Show all**. |
| Single-choice filter | Choosing an option shows only it. |
| Time filter | **Any time**, **Last hour**, **Last 24 hours**, **Last 7 days**, **Last 30 days** |
| Severity filter | Critical, High, Medium, Low, Info |

Some pages keep filters in the address, so a link reopens the same view. Those pages show chips under **Filtered by**, each with a remove button, and **Clear all**.

When filters hide every row, the table shows "No results match the current filters."

## Sorting and columns

- Select a column header to sort by it. Select it again to reverse the order. Tables paged by the server do not sort.
- Drag a column edge to resize it, or focus the handle **Resize {header} column** and press Left or Right.
- Open **Table options** (the three dots) > **Columns** to show, hide and reorder columns, and to set **Row density** to **Comfortable** or **Compact**. **Reset columns** returns to the standard layout. At least one column stays visible.

## Saved views

On pages that support them, **Table options** > **Views** saves the current layout: sort, filters, search, column order, hidden columns, page size and density.

1. Arrange the table.
2. Open **Views** and select **Save current view**.
3. To change a saved view, arrange the table and select **Update "{name}"**. **Manage views** renames and deletes views.

An unsaved change shows a dot and **| Unsaved** on the view name.

## Paging and selection

Tables show 10 rows per page by default. **Rows per page** offers 10, 25, 50 and 100. The pager shows the range and **Page {n} of {m}**, with **First page**, **Previous page**, **Next page** and **Last page**.

Tick rows to select them. The header checkbox selects every filtered row across pages, or every row on the page in a table paged by the server. The bulk bar shows "{n} selected" and the page's bulk actions, with **Clear**.

## Export

Where a page offers it, **Export CSV ({n})** downloads the rows currently loaded. Cells that a spreadsheet could run as formulas are neutralized.

## States

| State | What you see |
| --- | --- |
| Loading | A skeleton that mirrors the toolbar and columns |
| Error | The error panel inside the table, with **Retry**. See [Error messages and codes](error-codes.md). |
| Empty | The page's own empty state, often with its primary action |
| Partial load | "Showing {loaded} of {total} {noun}, {withheld} not loaded." with **Load more** |

A disabled control shows the reason in a tooltip when you point at it.

## Related

- [Console layout and navigation](../concepts/console-layout.md)
- [Error messages and codes](error-codes.md)
- [Manage your profile and preferences](../account/manage-your-profile.md)
