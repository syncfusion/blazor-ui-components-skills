# DOM Virtualization — Syncfusion Blazor DataGrid

## Table of Contents
- [Availability](#availability)
- [Overview](#overview)
- [Enable DOM Virtualization](#enable-dom-virtualization)
- [Settings: RowBuffer and MaxRenderedRows](#settings-rowbuffer-and-maxrenderedrows)
- [Height and Row Height](#height-and-row-height)
- [Combine with Row Virtualization or Paging](#combine-with-row-virtualization-or-paging)
- [Detail Template](#detail-template)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

---

## Availability

> DOM virtualization is described in the Syncfusion Grid SDK docs (`dom-virtualization.md`, PR #667). It is **not in any published `Syncfusion.Blazor.Grid` package up to 35.2.17**, and the API reference does not list `EnableDomVirtualization` yet.

Check your package before you use it. On 35.2.17 the samples on this page build and run, but nothing is virtualized:

- `EnableDomVirtualization="true"` gives **no warning**. `SfGrid` captures unknown attributes (`UnMatchedAttributes`) and writes them to the HTML element, so the setting is ignored silently.
- `<GridDomVirtualizationSettings>` gives only the build warning `RZ10012: Found markup element with unexpected name 'GridDomVirtualizationSettings'` and renders as an unknown HTML tag.

The risk is real. The enable sample below, with 100,000 records and no paging, renders **all 100,000 rows** on 35.2.17. In a test harness that single render took about 144 seconds. Until your package has the feature, use [paging](paging.md) or [row virtualization](virtual-scrolling.md) for large data.

To confirm support, check that `SfGrid<T>` has an `EnableDomVirtualization` parameter (IntelliSense or the API reference) and that the build has no `RZ10012` warning for `GridDomVirtualizationSettings`.

The rest of this page follows the documentation. It could not be tested against a published build.

---

## Overview

DOM virtualization limits how many row elements the grid keeps in the browser's DOM. The grid renders only the rows the viewport needs and reuses row elements while the user scrolls.

It changes **rendering only**. All records stay in memory, and nothing is loaded on demand. Compare it with the other large-data options:

| Option | What it limits | Data loading |
|---|---|---|
| Paging (`AllowPaging`) | Records shown per page | One page per request with remote data |
| Row virtualization (`EnableVirtualization`) | Records fetched and rendered for the viewport | Blocks of rows on demand |
| DOM virtualization (`EnableDomVirtualization`) | Row elements kept in the DOM | None: the grid still holds the full data |

Use DOM virtualization when the grid must show many rows from data that is already in memory, and DOM size is the bottleneck. Use paging or row virtualization when memory or network load is also a concern.

---

## Enable DOM Virtualization

Set `EnableDomVirtualization="true"` and give the grid a measurable height.

```razor
@using Syncfusion.Blazor.Grids

<SfGrid TValue="Order" DataSource="@Orders" Height="400px" RowHeight="36"
        EnableDomVirtualization="true">
    <GridColumns>
        <GridColumn Field="@nameof(Order.OrderID)" HeaderText="Order ID" Width="120" />
        <GridColumn Field="@nameof(Order.CustomerID)" HeaderText="Customer ID" Width="150" />
        <GridColumn Field="@nameof(Order.EmployeeID)" HeaderText="Employee ID" Width="130" />
        <GridColumn Field="@nameof(Order.Freight)" HeaderText="Freight" Format="C2" Width="120" />
        <GridColumn Field="@nameof(Order.ShipCountry)" HeaderText="Ship Country" Width="150" />
    </GridColumns>
</SfGrid>

@code {
    private List<Order> Orders { get; set; } = Order.GetAllRecords();

    public class Order
    {
        public int OrderID { get; set; }
        public string CustomerID { get; set; } = string.Empty;
        public int EmployeeID { get; set; }
        public double Freight { get; set; }
        public string ShipCountry { get; set; } = string.Empty;

        public static List<Order> GetAllRecords() =>
            Enumerable.Range(1, 100000).Select(i => new Order
            {
                OrderID = i,
                CustomerID = $"Customer {i}",
                EmployeeID = (i % 10) + 1,
                Freight = (i % 100) + 10,
                ShipCountry = "USA"
            }).ToList();
    }
}
```

On a package without the feature, this grid renders every row. See [Availability](#availability).

---

## Settings: RowBuffer and MaxRenderedRows

Configure the feature with the `GridDomVirtualizationSettings` child component. Unlike most grid settings components, it takes `TValue`.

```razor
<GridDomVirtualizationSettings TValue="Order" RowBuffer="5" MaxRenderedRows="500" />
```

| Property | Type | Default | Description |
|---|---|---|---|
| `RowBuffer` | `int?` | `null`, treated as `0` | Extra rows rendered above and below the visible viewport |
| `MaxRenderedRows` | `int?` | `500` | Most row elements the grid keeps in the DOM |

- **`RowBuffer`.** A buffer keeps nearby rows ready, so fast scrolling shows fewer blank rows. Each buffered row is another DOM element, so keep it small. Start at `0` and raise it only if scrolling shows gaps.
- **`MaxRenderedRows`.** It must cover the visible rows plus the buffer on both sides. Rule of thumb: at least `visible rows + 2 × RowBuffer`. A 400px viewport with `RowHeight="36"` shows about 11 rows, so `RowBuffer="5"` needs at least 21. The default of 500 covers most layouts. Raise it only for very tall viewports.

The docs text calls this the `DomVirtualizationSettings` property; the samples use the `<GridDomVirtualizationSettings>` component. Use the component form.

---

## Height and Row Height

The grid needs a measurable viewport to work out which rows to render:

- Set `Height` to a fixed value, such as `Height="400px"`, to give the grid its own scroll area.
- Or use `Height="auto"` when the parent layout gives the grid a measurable height, for example a flex or grid container with a set height.

Row height affects the scroll range and where unmeasured rows are placed:

- **Fixed row height.** When all rows have the same height, set `RowHeight` to it. The grid then has an exact baseline for row positions and the scrollbar.
- **Variable row height.** The grid measures rows as they render and updates positions as it goes. It does not measure the whole data source up front. Expect the scrollbar to adjust slightly while the user scrolls through rows of different heights.

---

## Combine with Row Virtualization or Paging

DOM virtualization can run with row virtualization or paging. Those decide which records are in view; DOM virtualization decides how many row elements are rendered for them.

```razor
@using Syncfusion.Blazor.Grids

<SfGrid TValue="Order" DataSource="@Orders" Height="400px" EnableVirtualization="true"
        EnableDomVirtualization="true">
    <GridPageSettings PageSize="50" />
    <GridDomVirtualizationSettings TValue="Order" RowBuffer="5" MaxRenderedRows="500" />
    <GridColumns>
        <GridColumn Field="@nameof(Order.OrderID)" HeaderText="Order ID" Width="120" />
        <GridColumn Field="@nameof(Order.CustomerID)" HeaderText="Customer ID" Width="150" />
        <GridColumn Field="@nameof(Order.Freight)" HeaderText="Freight" Format="C2" Width="120" />
    </GridColumns>
</SfGrid>
```

With row virtualization, the grid already renders only about one `PageSize` block of rows, so DOM virtualization adds less. On 35.2.17 this sample works as a normal row-virtualized grid (50 rows rendered) and ignores the DOM settings.

---

## Detail Template

The documentation says DOM virtualization supports detail templates: the grid measures each expanded detail row and includes its height in the scroll calculations, with no extra setup.

```razor
<SfGrid TValue="Order" DataSource="@Orders" Height="400px" EnableDomVirtualization="true">
    <GridDomVirtualizationSettings TValue="Order" RowBuffer="5" />
    <GridTemplates>
        <DetailTemplate>
            @{
                var order = context as Order;
                <div>Customer: @order?.CustomerID</div>
            }
        </DetailTemplate>
    </GridTemplates>
    <GridColumns>...</GridColumns>
</SfGrid>
```

The documentation's own sample also sets `EnableVirtualization="true"`. That conflicts with the row virtualization limitations in [virtual-scrolling.md](virtual-scrolling.md#row-virtualization-limitations), which list detail templates as not compatible. The sample above therefore uses DOM virtualization without row virtualization. Test detail rows with row virtualization before you combine them.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| All rows render; the page is slow or freezes | Package does not have the feature, so `EnableDomVirtualization` is ignored silently | Check [Availability](#availability). Use paging or `EnableVirtualization` until the feature ships. |
| Build warning `RZ10012` for `GridDomVirtualizationSettings` | Component not in your package | Same as above. Treat the warning as an error. |
| Blank rows while scrolling fast | `RowBuffer` too small | Raise `RowBuffer` a little, such as to 3–5. |
| Rows missing in a tall viewport | `MaxRenderedRows` is below visible rows plus the buffer | Raise `MaxRenderedRows` to at least `visible rows + 2 × RowBuffer`. |
| No virtualization, or rows render outside the grid | No measurable height | Set `Height`, or give the parent a height when you use `Height="auto"`. |
| Scrollbar jumps while scrolling | Variable row heights being measured | Set `RowHeight` when rows have the same height; keep templates a stable height. |
| Memory use stays high | DOM virtualization does not reduce data in memory | Use paging, row virtualization, or remote data. |

---

## Best Practices

- Confirm the feature is in your package first: the silent fallback renders every row.
- Keep `RowBuffer` as small as gives smooth scrolling.
- Leave `MaxRenderedRows` at 500 unless the viewport plus buffer needs more.
- Set `RowHeight` when rows share one height.
- Keep row and column templates light; each rendered row runs them.
- When memory or network load matters too, use paging or row virtualization, alone or with DOM virtualization.
