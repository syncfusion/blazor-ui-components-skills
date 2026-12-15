# Accessibility and Keyboard Navigation — Syncfusion Blazor DataGrid

## Table of Contents
- [Standards Support](#standards-support)
- [WAI-ARIA Attributes](#wai-aria-attributes)
- [Give the Grid an Accessible Name](#give-the-grid-an-accessible-name)
- [Known Accessibility Checker Findings](#known-accessibility-checker-findings)
- [Default Keyboard Shortcuts](#default-keyboard-shortcuts)
- [Remap Cell Navigation Keys with GridKeySettings](#remap-cell-navigation-keys-with-gridkeysettings)
- [Custom Keyboard Shortcuts with KeyboardShortcuts](#custom-keyboard-shortcuts-with-keyboardshortcuts)
- [Choosing Custom Keys](#choosing-custom-keys)
- [Testing Accessibility](#testing-accessibility)
- [Troubleshooting](#troubleshooting)

---

## Standards Support

The DataGrid follows the [WAI-ARIA grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) and targets WCAG 2.2 AA, Section 508 and ADA. Syncfusion rates the support as follows:

| Criterion | Level | Notes |
|---|---|---|
| WCAG 2.2 | AA | Most criteria, such as contrast (1.4.3) and keyboard access (2.1.1); some complex interactions have gaps |
| Section 508 | Partial | Minor gaps in advanced interactive elements |
| Screen readers | Yes | ARIA roles for JAWS and NVDA |
| Right-to-left | Yes | Set `EnableRtl="true"` |
| Color contrast | Yes | Built-in themes meet the WCAG 2.2 minimum ratios |
| Mobile | Yes | Touch navigation and mobile screen readers |
| Keyboard navigation | Partial | Standard keys work; some advanced features, such as filtering, have limits |
| axe-core checks | Partial | Some known findings, listed [below](#known-accessibility-checker-findings) |

Your templates, custom CSS and toolbar items can break these guarantees. The grid cannot make custom content accessible for you.

---

## WAI-ARIA Attributes

The grid renders these roles and attributes. The "Seen" column records what a 35.2.17 grid rendered in a test with paging, sorting, filtering, grouping, a checkbox column and the search toolbar.

| Attribute | Where | Seen in 35.2.17 |
|---|---|---|
| `role="grid"` | Root element (`#{ID}`) | Yes |
| `role="row"`, `role="rowgroup"` | Rows; header, content and grouped row containers | Yes |
| `role="columnheader"` | Header cells | Yes |
| `role="gridcell"` | Data cells | Yes |
| `role="button"` | Interactive icons, such as group expand and pager buttons | Yes |
| `role="navigation"` | Pager | Yes |
| `role="presentation"` | Layout tables hidden from assistive technology | Yes |
| `role="searchbox"` | Toolbar search input (the docs say `role="search"`; the grid's own code uses `searchbox`) | In code |
| `aria-colindex`, `aria-rowindex` | Cells and rows | Yes |
| `aria-sort` | Header cells: `none`, `ascending` or `descending` | Yes |
| `aria-expanded` | Group captions and detail rows | Yes (grouped grid) |
| `aria-describedby` | Header cells, pointing to a hidden description of enabled features | Yes |
| `aria-hidden` | Decorative elements | Yes |
| `aria-selected` | Selected rows and cells | In code |
| `aria-rowspan`, `aria-colspan` | Spanned cells | In code |
| `aria-labelledby` | Checkboxes in filter lists and dialogs | In code |

The header and content are two separate tables. Automated tools may warn about this. Screen readers read the grid correctly.

---

## Give the Grid an Accessible Name

A grid without a name is a known axe-core finding. `SfGrid` passes unknown attributes to its root element, which has `role="grid"`, so set `aria-label` (or `aria-labelledby`) directly on the component:

```razor
<h2 id="orders-heading">Customer orders</h2>

<SfGrid TValue="OrderData" DataSource="@Orders" aria-labelledby="orders-heading" AllowPaging="true">
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="110" />
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="140" />
    </GridColumns>
</SfGrid>
```

Verified on 35.2.17: `aria-label="Customer orders"` renders on the `role="grid"` element. Prefer `aria-labelledby` when a visible heading already names the grid.

---

## Known Accessibility Checker Findings

| Finding | Cause | Fix |
|---|---|---|
| Grid has no programmatic name | No label set | Add `aria-label` or `aria-labelledby` to `SfGrid`, as shown above |
| `aria-required-children` | Grid rendered without some features, or with toolbar and grouping | Check the structure is intended; record it as a known false positive |
| `color-contrast` | Toolbar search item; custom themes | Adjust theme variables or CSS to reach 4.5:1 for text |
| Invalid explicit roles on `<tr>`, `<th>`, `<td>` | The grid sets `row`, `columnheader`, `gridcell` on table elements | Confirm keyboard and screen reader use still work; record the exception |
| `role="button"` with `rowgroup` descendants | Buttons in toolbar cells | Keep the DOM order; check focus order by hand |
| Content not in a landmark | Page has no landmarks | Wrap the page in `<header>`, `<main>`, `<nav>` |
| Several search regions without unique labels | More than one grid with a search toolbar | Give each grid its own label |
| `rowgroup` not owned by a grid | Grouped content moved outside the grid element | Keep grouped content inside the `role="grid"` element |

When you change styles, keep a visible focus indicator and a logical focus order.

---

## Default Keyboard Shortcuts

The grid follows the ARIA grid [keyboard interaction](https://www.w3.org/WAI/ARIA/apg/patterns/grid/#keyboard-interaction) model. Keys apply to the area that has focus. On a Mac, use ⌘ for Ctrl and ⌥ for Alt unless noted. If the user has swapped Command and Control in macOS settings, swap them here too.

### Focus and navigation

| Windows | Mac | Action |
|---|---|---|
| <kbd>Alt</kbd>+<kbd>J</kbd> | <kbd>⌥</kbd>+<kbd>J</kbd> | Move focus to the grid (works from anywhere on the page) |
| <kbd>Alt</kbd>+<kbd>W</kbd> | <kbd>⌥</kbd>+<kbd>W</kbd> | Move focus to the grid content |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> | same | Move one cell |
| <kbd>Enter</kbd> / <kbd>Shift</kbd>+<kbd>Enter</kbd> | same | Move down / up one cell |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | same | Move right / left one cell |
| <kbd>Home</kbd> / <kbd>End</kbd> | <kbd>Fn</kbd>+<kbd>←</kbd> / <kbd>Fn</kbd>+<kbd>→</kbd> | First / last cell in the row |
| <kbd>Ctrl</kbd>+<kbd>Home</kbd> / <kbd>Ctrl</kbd>+<kbd>End</kbd> | <kbd>⌘</kbd>+<kbd>Fn</kbd>+<kbd>←</kbd> / <kbd>→</kbd> | First cell of the first row / last cell of the last row |

### Selection

| Windows | Action |
|---|---|
| Arrows, <kbd>Enter</kbd>, <kbd>Shift</kbd>+<kbd>Enter</kbd> | Move the row or cell selection |
| <kbd>Shift</kbd>+arrows | Extend the selection |
| <kbd>Space</kbd> | Select or clear the focused checkbox row |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | Select all rows or cells on the current page |
| <kbd>Esc</kbd> | Clear the selection |

### Header

| Windows | Action |
|---|---|
| <kbd>Enter</kbd> | Sort the focused column; press again to reverse the direction |
| <kbd>Ctrl</kbd>+<kbd>Enter</kbd> (Mac <kbd>⌘</kbd>+<kbd>Enter</kbd>) | Add the focused column to a multi-column sort |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | Remove the sort from the focused column |
| <kbd>Ctrl</kbd>+<kbd>Space</kbd> | Group or ungroup by the focused column |
| <kbd>Ctrl</kbd>+<kbd>←</kbd> / <kbd>→</kbd> | Move the focused column left / right (with `AllowReordering`) |
| <kbd>Alt</kbd>+<kbd>↓</kbd> | Open the filter menu, or the column menu when it is enabled |
| <kbd>↓</kbd> | Move to the filter bar |
| <kbd>Space</kbd> | Toggle the header checkbox |

### Grouping and detail rows

| Windows | Action |
|---|---|
| <kbd>→</kbd> / <kbd>←</kbd> on a caption | Expand / collapse that group |
| <kbd>Alt</kbd>+<kbd>↓</kbd> / <kbd>Alt</kbd>+<kbd>↑</kbd> | Expand / collapse the selected group or detail row |
| <kbd>Ctrl</kbd>+<kbd>↓</kbd> / <kbd>Ctrl</kbd>+<kbd>↑</kbd> | Expand / collapse all visible groups or detail rows |
| <kbd>Enter</kbd> on a detail row | Toggle the detail row |

With `EnableVirtualization`, <kbd>Ctrl</kbd>+<kbd>↑</kbd> / <kbd>↓</kbd> move to the first / last row of the column instead, and <kbd>PageUp</kbd> / <kbd>PageDown</kbd> scroll one viewport.

### Editing

| Windows | Mac | Action |
|---|---|---|
| <kbd>F2</kbd> | <kbd>F2</kbd> | Edit the selected row (Normal, Dialog) or cell (Batch) |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Save (Normal, Dialog); save and edit the cell below (Batch) |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | same | Save and edit the cell above (Batch) |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | same | Next / previous editable cell; in Batch mode, save the cell first |
| <kbd>Insert</kbd> | <kbd>⌥</kbd>+<kbd>Enter</kbd> | Add a row at `NewRowPosition` |
| <kbd>Delete</kbd> | <kbd>Delete</kbd> | Delete the selected record |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Cancel the edit |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | <kbd>⌘</kbd>+<kbd>Z</kbd> / <kbd>⌘</kbd>+<kbd>⇧</kbd>+<kbd>Z</kbd> | Undo / redo in Batch mode; only with `EnableUndoRedo` (see [editing.md](editing.md)) |

### Pager, print and clipboard

| Windows | Mac | Action |
|---|---|---|
| <kbd>PageUp</kbd> / <kbd>PageDown</kbd> | <kbd>←</kbd> / <kbd>→</kbd> in the pager | Previous / next page |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>PageUp</kbd> / <kbd>PageDown</kbd>, or <kbd>Home</kbd> / <kbd>End</kbd> in the pager | <kbd>Fn</kbd>+<kbd>←</kbd> / <kbd>→</kbd> | First / last page |
| <kbd>Tab</kbd>, <kbd>Enter</kbd> / <kbd>Space</kbd> in the pager | same | Move between and activate pager items |
| <kbd>Ctrl</kbd>+<kbd>P</kbd> | <kbd>⌘</kbd>+<kbd>P</kbd> | Print the grid |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | <kbd>⌘</kbd>+<kbd>C</kbd> | Copy the selection (see [clipboard.md](clipboard.md)) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> | <kbd>⌘</kbd>+<kbd>⇧</kbd>+<kbd>H</kbd> | Copy the selection with headers |

These tables come from the Syncfusion accessibility page, corrected against the 35.2.17 code. The header sort keys behave like mouse clicks: <kbd>Enter</kbd> is a click, <kbd>Ctrl</kbd>+<kbd>Enter</kbd> a Ctrl+click and <kbd>Shift</kbd>+<kbd>Enter</kbd> a Shift+click. Only the cell movement keys (arrows, Enter) were tested by pressing them; see the next section.

Each header cell's `aria-describedby` points to hidden text that screen readers announce: "Press Enter to sort" on an unsorted column, "Sorted in descending order" on a sorted one (verified on 35.2.17).

---

## Remap Cell Navigation Keys with GridKeySettings

`GridKeySettings` is the way to change navigation keys in released packages (35.2.17 and earlier). It controls only the four cell-movement actions. Each property is a comma-separated list of key names; a key not in the list no longer runs that action.

| Property | Default |
|---|---|
| `MoveUpCell` | `ShiftEnter,ArrowUp,ShiftUp` |
| `MoveDownCell` | `Enter,ArrowDown,ShiftDown` |
| `MoveLeftCell` | `ShiftTab,ArrowLeft,ShiftLeft` |
| `MoveRightCell` | `Tab,ArrowRight,ShiftRight` |

Key names the grid recognizes: `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`, `ShiftUp`, `ShiftDown`, `ShiftLeft`, `ShiftRight`, `CtrlUp`, `CtrlDown`, `CtrlLeft`, `CtrlRight`, `AltUp`, `AltDown`, `Enter`, `ShiftEnter`, `CtrlEnter`, `Tab`, `ShiftTab`, `Home`, `End`, `CtrlHome`, `CtrlEnd`, `PageUp`, `PageDown`, `AltPageUp`, `AltPageDown`, `CtrlAltPageUp`, `CtrlAltPageDown`, `Space`, `CtrlSpace`, `Escape`, `F2`, `Insert`, `Delete`, `CtrlA`, `AltW`. Names are case-sensitive, and the list must not contain spaces: `"ArrowDown, ShiftDown"` does not match `ShiftDown`.

This grid stops <kbd>Enter</kbd> from moving down, which suits data-entry users who expect Enter to do nothing, and adds <kbd>Alt</kbd>+<kbd>↑</kbd> as an extra "move up" key:

```razor
@using Syncfusion.Blazor.Grids

<SfGrid TValue="OrderData" DataSource="@Orders" AllowPaging="true" aria-label="Orders">
    <GridKeySettings MoveDownCell="ArrowDown,ShiftDown" MoveUpCell="ArrowUp,ShiftUp,AltUp" />
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="110" />
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="140" />
    </GridColumns>
</SfGrid>
```

Verified on 35.2.17 by pressing keys on a data cell: by default <kbd>Enter</kbd> moves down and <kbd>Alt</kbd>+<kbd>↑</kbd> does nothing; with these settings <kbd>Enter</kbd> no longer moves down and <kbd>Alt</kbd>+<kbd>↑</kbd> moves up.

These lists change cell movement only. Other actions bound to the same key, such as saving an edit with <kbd>Enter</kbd>, were not tested.

---

## Custom Keyboard Shortcuts with KeyboardShortcuts

> **Availability:** documented in the Syncfusion Grid SDK accessibility page (PR #625), but **not in any published `Syncfusion.Blazor.Grid` package up to 35.2.17** and not in the API reference. On 35.2.17 the samples fail to build with `CS0246: The type or namespace name 'GridCustomKeyboardShortcuts' could not be found`. Use [GridKeySettings](#remap-cell-navigation-keys-with-gridkeysettings) until the feature ships. This section follows the documentation and could not be tested.

The documented API replaces or disables the shortcut for any grid action. Assign a `GridCustomKeyboardShortcuts` object to the `KeyboardShortcuts` parameter of `SfGrid`. It has one dictionary per grid area, each mapping a `GridKeyboardAction` value to a key string such as `"Alt+S"` or `"Ctrl+Shift+H"`. Actions you do not list keep their defaults.

| Category | Applies when focus is on | Actions |
|---|---|---|
| `DataCell` | A data cell | `NavigateUp`, `NavigateDown`, `NavigateLeft`, `NavigateRight`, `NavigateRowStart`, `NavigateRowEnd`, `NavigateGridStart`, `NavigateGridEnd`, `StartEdit`, `AddRecord`, `DeleteRecord`, `SelectAll`, `PageUp`, `PageDown`, `SelectToggle`, `Undo`, `Redo` |
| `Header` | A header cell | `SortColumn`, `ToggleHeaderCheckbox`, `MoveFocusToFirstRow`, `NavigateLeft`, `NavigateRight`, `GroupColumn`, `ReorderColumnLeft`, `ReorderColumnRight`, `FocusFilterBar`, `OpenColumnMenu`, `OpenFilterMenu` |
| `EditCell` | A cell in edit mode | `Escape`, `EditEndAndTabNext`, `EditEndAndShiftTabPrev` |
| `GroupRow` | A group caption row | `ExpandGroup`, `CollapseGroup`, `ExpandAllGroup`, `CollapseAllGroup` |
| `DetailRow` | A row with a detail template | `ExpandDetailRow`, `CollapseDetailRow`, `ExpandAllDetailRows`, `CollapseAllDetailRows` |
| `Common` | Anywhere in the grid | `Print`, `Copy`, `CopyWithHeaders`, `Paste` |

Default keys per action match the [Default Keyboard Shortcuts](#default-keyboard-shortcuts) tables. Two notes on the documented defaults:

- In `DataCell`, the docs list only <kbd>Shift</kbd>+<kbd>Enter</kbd> for `NavigateUp` and only <kbd>Shift</kbd>+<kbd>Tab</kbd> for `NavigateLeft`. In released builds the arrow keys also move up and left (see the `GridKeySettings` defaults), so expect the arrows to be included.
- In `Header`, `OpenColumnMenu` and `OpenFilterMenu` share <kbd>Alt</kbd>+<kbd>↓</kbd>. Give them different keys if a grid has both.

### Example: replace and disable shortcuts

This example avoids keys that browsers and screen readers use, and avoids reusing a key across categories. Mapping an action to `string.Empty` disables it.

```razor
@using Syncfusion.Blazor.Grids

<SfGrid TValue="OrderData" DataSource="@Orders" AllowPaging="true" AllowSorting="true" AllowGrouping="true"
        KeyboardShortcuts="@Shortcuts" aria-label="Orders">
    <GridEditSettings AllowEditing="true" AllowAdding="true" AllowDeleting="true" />
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="110" />
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="140" />
    </GridColumns>
</SfGrid>

@code {
    private List<OrderData> Orders = OrderData.GetAllRecords();

    private GridCustomKeyboardShortcuts Shortcuts { get; } = new()
    {
        Header = new Dictionary<GridKeyboardAction, string>
        {
            { GridKeyboardAction.SortColumn, "Alt+S" },
            { GridKeyboardAction.GroupColumn, string.Empty }   // grouping from the keyboard is disabled
        },
        DataCell = new Dictionary<GridKeyboardAction, string>
        {
            { GridKeyboardAction.StartEdit, "Alt+E" },
            { GridKeyboardAction.AddRecord, "Alt+N" },
            { GridKeyboardAction.DeleteRecord, string.Empty }  // the Delete key no longer deletes
        }
    };
}
```

The documentation does not settle these points; confirm them when the feature ships:

- The exact key-string grammar: modifier order, case, and the names of arrows and other special keys.
- Whether one action can take several keys through the custom API, as the defaults do.
- Whether a custom key also stops the default key for that action (it should, since the docs say a custom value replaces the default).

---

## Choosing Custom Keys

Custom keys affect every keyboard and screen reader user, so choose them with care (WCAG 2.1.4 Character Key Shortcuts and 2.1.1 Keyboard):

- **Avoid browser keys:** <kbd>Ctrl</kbd>+<kbd>F</kbd> (find), <kbd>Ctrl</kbd>+<kbd>P</kbd> (print), <kbd>Ctrl</kbd>+<kbd>U</kbd> (view source), <kbd>Ctrl</kbd>+<kbd>O</kbd> (open), <kbd>Ctrl</kbd>+<kbd>W</kbd>, <kbd>Ctrl</kbd>+<kbd>T</kbd>, <kbd>Ctrl</kbd>+<kbd>L</kbd>.
- **Do not move clipboard keys:** <kbd>Ctrl</kbd>+<kbd>C</kbd> and <kbd>Ctrl</kbd>+<kbd>V</kbd> mean copy and paste everywhere else. Reusing them for expand or collapse confuses users.
- **Avoid screen reader keys:** NVDA and JAWS use <kbd>Insert</kbd> and <kbd>CapsLock</kbd> combinations, and browse-mode letter keys.
- **Keep the grid's global keys free:** <kbd>Alt</kbd>+<kbd>J</kbd> focuses the grid from anywhere on the page, and <kbd>Alt</kbd>+<kbd>W</kbd> moves to the content. Do not reuse them for other actions.
- **Do not reuse one key across categories** where focus can move between them, such as `Header` and `Common`.
- **Check Mac and non-US layouts:** <kbd>Alt</kbd>/<kbd>⌥</kbd>+letter types special characters on a Mac (for example, ⌥+W types ∑) and on many European layouts.
- **Tell users.** List custom keys in your app's help, and keep the defaults where you can.

The sample on the Syncfusion page maps <kbd>Ctrl</kbd>+<kbd>F</kbd> to both `OpenFilterMenu` and `Print`, <kbd>Ctrl</kbd>+<kbd>U</kbd> to both `NavigateGridStart` and `Copy`, <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>V</kbd> to expand / collapse all groups, <kbd>Ctrl</kbd>+<kbd>P</kbd> to `Paste`, and <kbd>Alt</kbd>+<kbd>J</kbd> to header `NavigateLeft`. Do not copy those mappings.

---

## Testing Accessibility

- Syncfusion validates the grid with [axe-core](https://www.nuget.org/packages/Deque.AxeCore.Playwright) in Playwright tests. Run the same checks on your pages, because templates and CSS change the result.
- Test by keyboard alone: reach the grid with <kbd>Tab</kbd> or <kbd>Alt</kbd>+<kbd>J</kbd>, then sort, filter, select, edit and page without a mouse.
- Test with NVDA or JAWS: column headers, sort state (`aria-sort`) and row and column position should be announced.
- Syncfusion's [interactive accessibility sample](https://blazor.syncfusion.com/accessibility/datagrid) shows the expected behavior.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `CS0246: ... 'GridCustomKeyboardShortcuts' could not be found` | Package up to 35.2.17 does not have `KeyboardShortcuts` | Use `GridKeySettings` for cell movement, or update when the feature ships |
| axe reports the grid has no name | No label set | Add `aria-label` or `aria-labelledby` on `SfGrid` |
| <kbd>Enter</kbd> moves focus down, users expect it not to | Default `MoveDownCell` includes `Enter` | `<GridKeySettings MoveDownCell="ArrowDown,ShiftDown" />` |
| A key added to `GridKeySettings` does nothing | Name not in the recognized list, wrong case, or a space after a comma | Use the exact names listed above, such as `AltUp`, not `Alt+Up`, with no spaces |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> does nothing | Undo needs Batch editing with `EnableUndoRedo` | See [editing.md](editing.md) |
| <kbd>Ctrl</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd> jumps rows instead of collapsing groups | Row virtualization is on | Expected: with `EnableVirtualization` these keys move to the first / last row |
| Focus is hard to see | Custom CSS removed the focus outline | Restore a visible focus style (see [style-and-appearance.md](style-and-appearance.md)) |
