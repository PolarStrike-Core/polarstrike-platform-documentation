---
description: "Use the controls every Console table shares: search, filters, sorting, columns, density, saved views, paging, selection and export."
tags: [Platform, Reference, Console]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Data tables

Most Console lists use the same table, so its controls work the same way on every page. This page explains them once.

<figure><picture><source srcset="../.gitbook/assets/platform-ops-data-table-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-data-table.webp" alt="A Console table with its search box, a filter, a sortable column, Table options, a selected row with the bulk bar, the rows per page control and the pager"></picture><figcaption><p>The parts of a table</p></figcaption></figure>

1. **Search node groups**: the search box. It narrows the rows to those that match what you type, and names what it searches. **Clear search** empties it.
2. **Default node policy**: a filter. Each filter button shows its name and **All**, or how many options you picked. See [Filters](#filters).
3. **Name**: a column header. Select it to sort by that column, and again to reverse the order. An arrow marks the sorted column.
4. **Table options**: the three dots at the end of the header row. It holds **Columns**, and **Views** on pages that save views.
5. **Collectors**: the checkbox before a row selects it. The checkbox in the header selects every row the filters show.
6. **1 selected**: the bulk bar, shown when rows are selected. It holds the page's bulk actions and **Clear**.
7. **Rows per page**: 10, 25, 50 or 100. Every table opens with 10.
8. **Next page**: one of the first, previous, next and last page buttons. Beside them, the table shows the range of rows shown and the page you are on.

## Filters

| Filter | How it works |
| --- | --- |
| Option list | Your choice applies at once. **Show all** brings every option back. At least one option stays picked. |
| Single choice | Choosing an option shows only the rows with it. |
| Time | **Any time**, **Last hour**, **Last 24 hours**, **Last 7 days** or **Last 30 days**. |
| Severity | Critical, High, Medium, Low and Info. |

Some pages keep the filters in the address, so a link opens the same view again. Those pages list the active filters as chips under **Filtered by**, each with a remove button, and **Clear all**. When the filters hide every row, the table says "No results match the current filters."

## Sort, resize and arrange columns

- Tables that load their rows page by page from the Control Plane sort only on the columns the Control Plane can sort.
- Drag a column's edge to resize it, or focus the edge and press the left or right arrow key.
- Open **Table options**, **Columns** to show, hide and reorder columns, and set **Row density** to comfortable or compact. **Reset columns** brings back the standard layout. At least one column stays visible.

## Save a view

On pages that offer views, **Table options**, **Views** keeps the current layout under a name: the sort, filters, search, column order, hidden columns, rows per page and density.

1. Arrange the table.
2. Open **Views** and select **Save current view**.
3. To change a saved view, arrange the table and choose to update it. **Manage views** renames and deletes views.

A view with unsaved changes shows a dot beside its name. **Save as new view** keeps the changes under a new name.

## Select rows

Tick rows to select them. On a table that holds all its rows, the header checkbox selects every row the filters show, on every page; on a table that loads page by page, it selects the rows of the page. The bulk bar says how many rows are on other pages, and one selection holds a limited number of rows.

## Export

Where a page offers it, **Export CSV** downloads the rows that are loaded, in the columns shown. A cell a spreadsheet could run as a formula is made harmless first.

## States

| State | What you see |
| --- | --- |
| Loading | A placeholder shaped like the toolbar and the columns. |
| Error | The error panel inside the table, with **Retry** where it helps. See [Error messages and codes](error-codes.md). |
| Empty | The page's own empty state, often with its main action. |
| Partly loaded | "Showing … of …, … not loaded." with **Load more**. Counts and charts on the page then describe only what is loaded. |

A control you cannot use explains why in a tooltip when you point at it.

## Next steps

- [Console layout and navigation](../concepts/console-layout.md)
- [Error messages and codes](error-codes.md)
- [Manage your profile and preferences](../account/manage-your-profile.md)
