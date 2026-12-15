# Column Resizing — Syncfusion Blazor DataGrid

## Table of Contents
1. [Enable Column Resizing](#enable-column-resizing)
2. [Min and Max Width](#min-and-max-width)
3. [Prevent Resizing](#prevent-resizing)
4. [AutoFit Columns](#autofit-columns)
5. [Resizing Modes](#resizing-modes)
6. [Resize Events](#resize-events)

---

## Enable Column Resizing

Enable column resizing by setting the `AllowResizing` property to **true**:

```razor
<SfGrid DataSource="@Orders" AllowResizing="true">
    <GridColumns>
        <GridColumn Field="OrderID" HeaderText="Order ID" Width="100"></GridColumn>
        <GridColumn Field="CustomerID" HeaderText="Customer ID" Width="120"></GridColumn>
        <GridColumn Field="Freight" HeaderText="Freight" Format="C2" Width="100"></GridColumn>
    </GridColumns>
</SfGrid>
```

Behavior:
- Click and drag the right edge of column header to resize
- Column width adjusts immediately during drag operation
- In RTL mode, drag the left edge of the header cell

---

## Min and Max Width

Restrict column resizing between minimum and maximum width values:

```razor
<SfGrid DataSource="@Orders" AllowResizing="true">
    <GridColumns>
        <GridColumn Field="OrderID" HeaderText="Order ID" 
                  MinWidth="100" MaxWidth="250" Width="120"></GridColumn>
        <GridColumn Field="CustomerID" HeaderText="Customer ID" 
                  MinWidth="120" MaxWidth="300" Width="150"></GridColumn>
        <GridColumn Field="Freight" HeaderText="Freight" 
                  MinWidth="80" MaxWidth="200" Width="100"></GridColumn>
    </GridColumns>
</SfGrid>
```

Properties:
- **MinWidth**: Minimum allowed column width (in pixels)
- **MaxWidth**: Maximum allowed column width (in pixels)
- When resizing exceeds the range, width is automatically restricted to the nearest valid value

> The `MinWidth` and `MaxWidth` properties are applied only during column resizing, not when resizing the browser window.

---

## Prevent Resizing

Disable resizing for specific columns by setting `AllowResizing` to **false**:

```razor
<SfGrid DataSource="@Orders" AllowResizing="true">
    <GridColumns>
        <GridColumn Field="OrderID" HeaderText="Order ID" Width="100"></GridColumn>
        <GridColumn Field="CustomerID" HeaderText="Customer ID" 
                  AllowResizing="false" Width="120"></GridColumn>
        <GridColumn Field="Freight" HeaderText="Freight" Width="100"></GridColumn>
    </GridColumns>
</SfGrid>
```

Column-level configuration:
- Override grid-level resizing for specific columns
- Prevent accidental width changes
- Maintain fixed-width columns

---

## AutoFit Columns

Automatically adjust column widths to fit content using the `AutoFitColumnsAsync` method:

```razor
<SfGrid @ref="Grid" DataSource="@Orders">
    <GridColumns>
        <GridColumn Field="OrderID" HeaderText="Order ID" Width="100"></GridColumn>
        <GridColumn Field="CustomerID" HeaderText="Customer ID" Width="120"></GridColumn>
        <GridColumn Field="ShipName" HeaderText="Ship Name" Width="150"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private SfGrid<OrderData> Grid;
    
    // AutoFit all columns
    public async Task AutoFitAllColumns()
    {
        await Grid.AutoFitColumnsAsync();
    }
    
    // AutoFit specific columns
    public async Task AutoFitSpecificColumns()
    {
        await Grid.AutoFitColumnsAsync(new string[] { "OrderID", "ShipName" });
    }
}
```

AutoFit options:
- **All columns**: `AutoFitColumnsAsync()` - no parameters
- **Specific columns**: `AutoFitColumnsAsync(string[])` - pass array of field names

Use cases:
- Initial grid rendering with varying content
- Dynamic data updates
- Content-based layout adjustment

`AutoFitColumnAsync(string fieldName)` fits a single column.

The grid-level `AutoFit` property (default `false`) is different: when `true`, the grid keeps each column at its configured `Width` instead of stretching columns to fill the grid. If the columns are narrower than the grid, empty space shows after the last column. A column with no `Width` still stretches to fill the grid.

---

## Resizing Modes

> **Availability:** documented in the Syncfusion Grid SDK docs (`column-resizing.md`, PR #668), but **not in any published `Syncfusion.Blazor.Grid` package up to 35.2.17**, and not yet in the API reference. Check that your package has `GridResizeSettings` before you use it. With 35.2.17 the markup below compiles but does nothing: Razor treats `<GridResizeSettings>` as an unknown HTML tag and only warns `RZ10012: Found markup element with unexpected name 'GridResizeSettings'`. Treat that warning as an error.

The resize mode decides how the grid shares its width among columns. Set it with `GridResizeSettings Mode`, either `ResizeMode.Default` or `ResizeMode.Auto`. The default is `Default`.

| Mode | Initial render | After AutoFit | When the user resizes a column |
|---|---|---|---|
| `Default` | Columns use their `Width` (or measured content with `AutoFit`). Leftover space shows after the last column. | No redistribution | Only the resized column changes width |
| `Auto` | The grid fills its width, using each column's `Width` as a proportional weight | Leftover space is shared in proportion to the measured widths | The width change is balanced across the other eligible columns, so the grid stays full |

In this sample the columns add up to 600px in an 800px grid. In `Auto` mode they grow in proportion to 100 : 150 : 200 : 150 to fill the 800px, roughly 133, 200, 267 and 200px.

```razor
@using Syncfusion.Blazor.Grids

<SfGrid DataSource="@Orders" AllowResizing="true" Width="800">
    <GridResizeSettings Mode="ResizeMode.Auto" />
    <GridColumns>
        <GridColumn Field="@nameof(OrderDetails.OrderID)" HeaderText="Order ID" Width="100"></GridColumn>
        <GridColumn Field="@nameof(OrderDetails.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderDetails.ShipCity)" HeaderText="Ship City" Width="200"></GridColumn>
        <GridColumn Field="@nameof(OrderDetails.ShipCountry)" HeaderText="Ship Country" Width="150"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private List<OrderDetails> Orders { get; set; } = new()
    {
        new() { OrderID = 10248, CustomerID = "VINET", ShipCity = "Reims", ShipCountry = "France" },
        new() { OrderID = 10249, CustomerID = "TOMSP", ShipCity = "Münster", ShipCountry = "Germany" },
        new() { OrderID = 10250, CustomerID = "HANAR", ShipCity = "Rio de Janeiro", ShipCountry = "Brazil" }
    };

    public class OrderDetails
    {
        public int OrderID { get; set; }
        public string CustomerID { get; set; } = string.Empty;
        public string ShipCity { get; set; } = string.Empty;
        public string ShipCountry { get; set; } = string.Empty;
    }
}
```

Which columns take part in `Auto` mode:

- `MinWidth` and `MaxWidth` limit how far a column grows or shrinks.
- Hidden columns and columns with `AllowResizing="false"` keep their width.
- With frozen columns, the width is shared across the frozen-left, movable and frozen-right parts.
- If those limits stop the grid from using its full width, empty space or a horizontal scrollbar can remain.

Use `Auto` when the grid should always fill its container, for example in a full-width page layout. Keep `Default` when columns need exact pixel widths, or when users expect resizing one column to leave the others alone.

The section above is taken from the documentation, because no published build contains the feature to test against. The pixel widths in the example are calculated from the documented rule, not measured.

---

## Resize Events

Handle column resizing events:

```razor
<SfGrid DataSource="@Orders" AllowResizing="true">
    <GridEvents OnResizeStart="OnResizeStart" ResizeStopped="ResizeStopped" 
               TValue="OrderData"></GridEvents>
    <GridColumns>
        <GridColumn Field="OrderID" Width="100"></GridColumn>
        <GridColumn Field="CustomerID" Width="120"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private void OnResizeStart(ResizeArgs args)
    {
        // Triggered before resizing starts.
        // Set args.Cancel = true to block resizing, for example for args.Column?.Field == "OrderID".
    }
    
    private void ResizeStopped(ResizeArgs args)
    {
        // Triggered after resizing completes. args.Column is the resized column.
    }
}
```

Available events (both receive `ResizeArgs`, with `Column` and `Cancel`):
- **OnResizeStart**: Fired before resizing begins (cancelable)
- **ResizeStopped**: Fired after resizing completes

