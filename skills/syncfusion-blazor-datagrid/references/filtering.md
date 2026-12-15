# Filtering — Syncfusion Blazor DataGrid

## Table of Contents
1. [Enable Filtering](#enable-filtering)
2. [Filter Types](#filter-types)
3. [Filter Bar](#filter-bar)
4. [Operator-Based Filtering in the Filter Bar](#operator-based-filtering-in-the-filter-bar)
5. [Filter Menu](#filter-menu)
6. [Excel-Like Filter](#excel-like-filter)
7. [Checkbox Filter](#checkbox-filter)
8. [Filter Operators](#filter-operators)
9. [WildCard and Like Operator Filter](#wildcard-and-like-operator-filter)
10. [Filtering with Case Sensitivity](#filtering-with-case-sensitivity)
11. [Validate Date Input in Filter Dialogs](#validate-date-input-in-filter-dialogs)
12. [Enable Different Filter for a Column](#enable-different-filter-for-a-column)
13. [Change Default Filter Operator for a Column](#change-default-filter-operator-for-a-column)
14. [Programmatic Filtering](#programmatic-filtering)
15. [Get Filtered Records](#get-filtered-records)
16. [Initial Filter State](#initial-filter-state)
17. [FilterTemplate (Custom Components)](#filtertemplate-custom-components)
18. [Filtering Events](#filtering-events)
19. [Filter Enum Column](#filter-enum-column)

> For AND/OR expressions across columns and nested condition groups in a Query Builder dialog, see [advanced-filtering.md](advanced-filtering.md) (`AllowAdvancedFiltering`, 35.2.17+).

---

## Enable Filtering

Set `AllowFiltering="true"` on the grid. Set `AllowFiltering="false"` on a `GridColumn` to disable for a specific column.

```razor
<SfGrid DataSource="@Orders" AllowFiltering="true">
    <GridFilterSettings Type="FilterType.FilterBar"></GridFilterSettings>
    <GridColumns>
        <GridColumn Field="OrderID"    AllowFiltering="true"  Width="120"></GridColumn>
        <GridColumn Field="CustomerID" AllowFiltering="false" Width="150"></GridColumn>
    </GridColumns>
</SfGrid>
```

---

## Filter Types

| `FilterType` | Description |
|---|---|
| `FilterBar` | Text inputs below column headers (default) |
| `Menu` | Popup dialog per column with operators |
| `Excel` | Excel-like dialog with checkbox list + search |
| `CheckBox` | Checkbox-only filter dialog |

---

## Filter Bar

```razor
<GridFilterSettings Type="FilterType.FilterBar" Mode="FilterBarMode.Immediate" ShowFilterBarStatus="true">
</GridFilterSettings>
```

- `Mode`: `OnEnter` (filter on Enter key) or `Immediate` (filter as you type)
- `ShowFilterBarStatus`: Shows active filter info in pager
- `ShowFilterBarOperator`: Shows an operator dropdown in each filter bar cell — see [Operator-Based Filtering](#operator-based-filtering-in-the-filter-bar)

**Custom Filter Bar Template** — Use `FilterTemplate` to replace the default text input (supports `SfDatePicker`, `SfNumericTextBox`, `SfComboBox`, `SfMultiSelect`):

```razor
<GridColumn Field="OrderDate" HeaderText="Order Date">
    <FilterTemplate>
        <SfDatePicker TValue="DateTime?" @bind-Value="@DateValue">
            <DatePickerEvents TValue="DateTime?" ValueChange="DatePickerValueChange"></DatePickerEvents>
        </SfDatePicker>
    </FilterTemplate>
</GridColumn>
@code {
    public DateTime? DateValue { get; set; }
    public async Task DatePickerValueChange(Syncfusion.Blazor.Calendars.ChangedEventArgs<DateTime?> args)
    {
        if (args.Value == null) await Grid.ClearFilteringAsync();
        else await Grid.FilterByColumnAsync("OrderDate", "equal", args.Value);
    }
}
```

**Hide Filter Bar for Template Column** — Use `FilterTemplate` with empty `<span>`:

```razor
<GridColumn HeaderText="Action">
    <Template><SfButton>Action</SfButton></Template>
    <FilterTemplate><span></span></FilterTemplate>
</GridColumn>
```

---

## Operator-Based Filtering in the Filter Bar

Enable the **`ShowFilterBarOperator`** property on `GridFilterSettings` to show an operator dropdown inside each filter bar cell. Users can select a filtering condition appropriate to the column type without typing operator expressions manually.

```razor
<GridFilterSettings Type="FilterType.FilterBar" ShowFilterBarOperator="true"></GridFilterSettings>
```

**How it works:**
- Clicking the filter icon in a filter bar cell opens an operator dropdown.
- Each cell also shows a **clear filter icon** that is *enabled* when a filter is active on that column and *disabled* otherwise.
- Input controls are generated per column data type for type-safe filtering.

**Column-type filter controls:**

| Data Type | Filter Control |
|---|---|
| String | Text input |
| Numeric | Numeric input |
| DateOnly | Date picker |
| TimeOnly | Time picker |
| DateTime | DateTime picker |
| Boolean | Dropdown (True / False) |

**Column-Level `ShowFilterBarOperator`** — Control the operator dropdown visibility per column using the `ShowFilterBarOperator` property on `GridColumn`. This is a nullable boolean (`bool?`) that works together with the grid-level setting:

| Column Value | Grid-Level `true` | Grid-Level `false` |
|---|---|---|
| `null` (default) | Inherits — dropdown shown | Inherits — dropdown hidden |
| `true` | Dropdown shown | Ignored — dropdown still hidden |
| `false` | Dropdown hidden for this column | Dropdown hidden |

> **Key rule:** When the parent `GridFilterSettings.ShowFilterBarOperator` is `false`, the column-level property is ignored and no dropdown is shown regardless of the column value.

```razor
<SfGrid DataSource="@GridData" AllowFiltering="true" AllowPaging="true">
    <GridFilterSettings Type="FilterType.FilterBar" ShowFilterBarOperator="true"></GridFilterSettings>
    <GridColumns>
        <GridColumn Field="OrderID"    HeaderText="Order ID"    FilterSettings="@(new FilterSettings { ShowFilterBarOperator = true })"  Width="100"></GridColumn>
        <GridColumn Field="CustomerID" HeaderText="Customer ID" FilterSettings="@(new FilterSettings { ShowFilterBarOperator = false })" Width="120"></GridColumn>
        <GridColumn Field="ShipCity"   HeaderText="Ship City"                                                                            Width="100"></GridColumn>
    </GridColumns>
</SfGrid>
```

In this example, `OrderID` shows the operator dropdown, `CustomerID` hides it (overrides the grid-level `true`), and `ShipCity` inherits the grid-level `true` (dropdown shown).

**Full example:**

```razor
@using Syncfusion.Blazor.Grids

<SfGrid DataSource="@GridData" AllowFiltering="true" AllowPaging="true" Height="273px">
    <GridPageSettings PageSize="5"></GridPageSettings>
    <GridFilterSettings Type="FilterType.FilterBar" ShowFilterBarOperator="true"></GridFilterSettings>
    <GridColumns>
        <GridColumn Field="OrderID"    HeaderText="Order ID"    TextAlign="TextAlign.Right" Width="100"></GridColumn>
        <GridColumn Field="CustomerID" HeaderText="Customer ID"                             Width="120"></GridColumn>
        <GridColumn Field="OrderDate"  HeaderText="Order Date"  Format="d"                  Width="100"></GridColumn>
        <GridColumn Field="ShipCity"   HeaderText="Ship City"                               Width="100"></GridColumn>
        <GridColumn Field="IsSelected" HeaderText="Is Selected"                             Width="100"></GridColumn>
    </GridColumns>
</SfGrid>
```

> **Limitation:** `ShowFilterBarOperator` (both grid-level and column-level) is applicable **only** when `FilterType.FilterBar` is used. It has no effect on Menu, Excel, or CheckBox filter types.

---

## Filter Menu

```razor
<GridFilterSettings Type="FilterType.Menu"></GridFilterSettings>
```

Per-column override: `FilterSettings="@(new FilterSettings { Type = FilterType.Menu })"` on `GridColumn`.

Default editors: **String** → `AutoComplete` | **Number** → `NumericTextBox` | **Boolean** → `DropDownList` | **Date** → `DatePicker` | **DateTime** → `DateTimePicker`

**Customize Operators** — Assign `List<Syncfusion.Blazor.Grids.IFilterOperator>` to `args.FilterOperators` in `FilterDialogOpening`. Implement `IFilterOperator` with `Value` and `Text` properties:

```razor
<GridEvents TValue="OrderData" FilterDialogOpening="FilterDialogOpeningHandler"></GridEvents>
@code {
    public class Operators : Syncfusion.Blazor.Grids.IFilterOperator
    {
        public string Value { get; set; }
        public string Text  { get; set; }
    }
    List<Syncfusion.Blazor.Grids.IFilterOperator> StringOperator = new List<Syncfusion.Blazor.Grids.IFilterOperator>
    {
        new Operators() { Value = "startswith", Text = "Starts With" },
        new Operators() { Value = "endswith",   Text = "Ends With"   },
        new Operators() { Value = "contains",   Text = "Contains"    },
        new Operators() { Value = "equal",      Text = "Equal"       },
        new Operators() { Value = "notequal",   Text = "Not Equal"   }
    };
    List<Syncfusion.Blazor.Grids.IFilterOperator> NumberOperator = new List<Syncfusion.Blazor.Grids.IFilterOperator>
    {
        new Operators() { Value = "equal", Text = "Equal" }, new Operators() { Value = "notequal", Text = "Not Equal" },
        new Operators() { Value = "greaterthan", Text = "Greater Than" }, new Operators() { Value = "lessthan", Text = "Less Than" }
    };
    List<Syncfusion.Blazor.Grids.IFilterOperator> DateOperator = new List<Syncfusion.Blazor.Grids.IFilterOperator>
    {
        new Operators() { Value = "equal", Text = "Equal" }, new Operators() { Value = "notequal", Text = "Not Equal" },
        new Operators() { Value = "greaterthan", Text = "After" }, new Operators() { Value = "lessthan", Text = "Before" }
    };
    List<Syncfusion.Blazor.Grids.IFilterOperator> BooleanOperator = new List<Syncfusion.Blazor.Grids.IFilterOperator>
    {
        new Operators() { Value = "equal", Text = "Equal" }, new Operators() { Value = "notequal", Text = "Not Equal" }
    };
    public async Task FilterDialogOpeningHandler(FilterDialogOpeningEventArgs args)
    {
        if (args.ColumnName == "CustomerID" || args.ColumnName == "ShipName") args.FilterOperators = StringOperator;
        else if (args.ColumnName == "OrderID")   args.FilterOperators = NumberOperator;
        else if (args.ColumnName == "OrderDate") args.FilterOperators = DateOperator;
        else if (args.ColumnName == "Verified")  args.FilterOperators = BooleanOperator;
    }
}
```

**FilterEditorSettings** — Customize built-in filter dialog editors (applies to both Menu and Excel dialogs):

```razor
<GridColumn Field="Freight" FilterSettings="@(new FilterSettings { Type = FilterType.Menu })"
            FilterEditorSettings="@(new NumericFilterParams { Params = new NumericTextBoxModel<object> { Min = 0, Step = 10 } })">
</GridColumn>
```

---

## Excel-Like Filter

```razor
<GridFilterSettings Type="FilterType.Excel"></GridFilterSettings>
```

**FilterChoiceCount** — Default 1000 items. Override in `FilterDialogOpening`: `args.FilterChoiceCount = 3000;`

> High `FilterChoiceCount` may slow dialog opening.

**FilterItemTemplate** — Customize display text in checkbox list:

```razor
<GridColumn Field="IsVerified" Type="ColumnType.Boolean" DisplayAsCheckBox="true">
    <FilterItemTemplate>
        @{ var item = (FilterItemTemplateContext)context; }
        <span>@(item.Value?.ToString() == "True" ? "Delivered" : "Not Delivered")</span>
    </FilterItemTemplate>
</GridColumn>
```

---

## Checkbox Filter

```razor
<GridFilterSettings Type="FilterType.CheckBox"></GridFilterSettings>
```

---

## Filter Operators

| Operator | Supported Types |
|---|---|
| `StartsWith`, `DoesNotStartWith`, `EndsWith`, `DoesNotEndWith`, `Contains`, `DoesNotContain` | String |
| `Equal`, `NotEqual` | String, Number, Boolean, Date |
| `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`, `Between` | Number, Date |
| `IsNull`, `IsNotNull` | String, Number, Date |
| `IsEmpty`, `IsNotEmpty` | String |

> Default `Operator` is `Equal` in `GridFilterSettings.Columns`.

---

## WildCard and Like Operator Filter

**WildCard** (`*` symbol) — Supported in all filter bar search modes:

| Pattern | Description |
|---|---|
| `a*b` | Starts with "a" and ends with "b" |
| `a*` | Starts with "a" |
| `*b` | Ends with "b" |
| `a` | Contains "a" |
| `ab*` | Contains "a", followed by any chars, then "b" |

**Like** (`%` symbol) — Supported in Filter Menu, Filter Bar (via `Operator` property), and Custom Filter of Excel type:

| Pattern | Description |
|---|---|
| `%ab%` | Contains "ab" |
| `ab%` | Ends with "ab" |
| `%ab` | Starts with "ab" |

---

## Filtering with Case Sensitivity

```razor
<GridFilterSettings EnableCaseSensitivity="@isCaseSensitive"></GridFilterSettings>
@code { private bool isCaseSensitive = false; }
```

---

## Validate Date Input in Filter Dialogs

Requires Syncfusion.Blazor.Grid **35.2.12 or later**. Older packages do not have the property and fail to build.

Set `EnableTemporalValidation="true"` on `GridFilterSettings` to stop a filter dialog from applying date text it cannot read. The default is `false`: the dialog does not check the text, and its button stays enabled.

```razor
@using Syncfusion.Blazor.Grids

<SfGrid DataSource="@Orders" AllowFiltering="true" Height="273px">
    <GridFilterSettings Type="Syncfusion.Blazor.Grids.FilterType.Menu" EnableTemporalValidation="true"></GridFilterSettings>
    <GridColumns>
        <GridColumn Field=@nameof(OrderData.OrderID) HeaderText="Order ID" Width="100"></GridColumn>
        <GridColumn Field=@nameof(OrderData.OrderDate) HeaderText="Order Date" Format="d" Type="ColumnType.Date" Width="120"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private List<OrderData> Orders = OrderData.GetAllRecords();

    public class OrderData
    {
        public int OrderID { get; set; }
        public DateTime? OrderDate { get; set; }

        public static List<OrderData> GetAllRecords() => Enumerable.Range(1, 9)
            .Select(i => new OrderData { OrderID = 10247 + i, OrderDate = new DateTime(2026, 1, i) })
            .ToList();
    }
}
```

**How it works.** The check runs when the date editor fires `change`, usually when the user leaves the field. If the editor holds text but its picker has no date, the dialog does two things:

- It shows "Enter a valid date value" under the editor.
- It disables its OK or Filter button.

Picking a valid date or clearing the field removes the message and enables the button again. Both dialogs also repeat the check when the button handler runs, so the filter is not applied while the text is invalid.

**Scope** (checked on 35.2.17):

| Case | Validated |
|---|---|
| Filter Menu dialog (`FilterType.Menu`) | Yes |
| Excel custom filter dialog (`FilterType.Excel`, for example **Date Filters** > **Between**) | Yes, each date field separately; OK stays disabled while either field is invalid |
| Filter bar, checkbox filter, Excel checkbox list | No: these have no date editor |
| Column types | `Date`, `DateTime` (including `DateTimeOffset`), `DateOnly`, `TimeOnly` |
| Operators `IsNull`, `IsNotNull` | Not validated: they take no value. The menu also skips `IsEmpty`/`IsNotEmpty` |
| An empty date field | Not an error |

The switch is grid-wide; there is no per-column setting.

**Localize the message** with the `Grid_InvalidDateFilter` key in your resource file. If no translation is registered, the code falls back to "Enter a valid date value."

**What counts as invalid** depends on the date picker. The grid checks one thing: the field has text, but the picker has no date for it. Text such as `abc` never parses. Whether the picker rejects a nonexistent date such as `2/30/2024`, or a date outside its `Min`/`Max` range, depends on its parsing in the browser; this was not tested.

---

## Enable Different Filter for a Column

```razor
<GridFilterSettings Type="Syncfusion.Blazor.Grids.FilterType.Menu"></GridFilterSettings>
<GridColumns>
    <GridColumn Field="OrderID"    FilterSettings="@(new FilterSettings { Type = FilterType.Menu })"     Width="100"></GridColumn>
    <GridColumn Field="CustomerID" FilterSettings="@(new FilterSettings { Type = FilterType.Excel })"    Width="120"></GridColumn>
    <GridColumn Field="Freight"    FilterSettings="@(new FilterSettings { Type = FilterType.CheckBox })" Width="100"></GridColumn>
</GridColumns>
```

> **Limitation:** `Menu`, `Excel`, and `CheckBox` filter types can be mixed across columns, but **cannot be combined with `FilterBar`**. The `FilterBar` type requires UI-level changes (a visible input row beneath headers) that are incompatible with the icon-based dialogs used by the other filter types. If you need different filter types per column, set the global `GridFilterSettings` type to `Menu`, `Excel`, or `CheckBox` — not `FilterBar`.

---

## Change Default Filter Operator for a Column

Default: `StartsWith` for string, `Equal` for numeric/boolean columns.

```razor
<GridColumn Field="OrderID"    FilterSettings="@(new FilterSettings { Operator = Syncfusion.Blazor.Operator.Equal })"      Width="100"></GridColumn>
<GridColumn Field="CustomerID" FilterSettings="@(new FilterSettings { Operator = Syncfusion.Blazor.Operator.StartsWith })" Width="120"></GridColumn>
<GridColumn Field="ShipCity"   FilterSettings="@(new FilterSettings { Operator = Syncfusion.Blazor.Operator.Contains })"   Width="100"></GridColumn>
```

---

## Programmatic Filtering

```razor
@code {
    await Grid.FilterByColumnAsync("OrderID", "equal", 10248);                                                   // single value
    await Grid.FilterByColumnAsync("CustomerID", "equal", new List<string> { "VINET", "TOMSP", "ERNSH" });       // multiple values
    await Grid.ClearFilteringAsync();                                                                            // clear all filters
    var filteredRecords = Grid.GetFilteredRecordsAsync();                                                        // get filtered (local)
    FilterData = (List<OrderData>)filteredRecords.Result;
    var filteredData = await Grid.GetFilteredRecordsAsync();                                                     // get filtered (remote)
    List<OrderData> filteredList = JsonConvert.DeserializeObject<List<OrderData>>(JsonConvert.SerializeObject(filteredData));
}
```

---

## Initial Filter State

**Declarative** — Define using `GridFilterColumn` inside `GridFilterSettings`:
```razor
<GridFilterSettings>
    <GridFilterColumns>
        <GridFilterColumn Field="ShipCity" MatchCase="false" Operator="Syncfusion.Blazor.Operator.StartsWith" Predicate="and" Value="@ShipCityValue"></GridFilterColumn>
        <GridFilterColumn Field="ShipName" MatchCase="false" Operator="Syncfusion.Blazor.Operator.StartsWith" Predicate="and" Value="@ShipNameValue"></GridFilterColumn>
    </GridFilterColumns>
</GridFilterSettings>
```

**Multiple Values (same/different columns via DataBound)** — Get column `Uid` via `GetColumnsAsync`, add `GridFilterColumn` entries to `Grid.FilterSettings.Columns`, then call `Grid.Refresh()`:
```razor
<GridEvents DataBound="DataBoundHandler" TValue="OrderData"></GridEvents>
@code {
    public bool Initialrender = true;
    public async Task DataBoundHandler()
    {
        var columns = await Grid.GetColumnsAsync();
        if (columns != null && Initialrender)
        {
            Initialrender = false;
            Grid.FilterSettings.Columns ??= new List<GridFilterColumn>();
            string custUid = columns[1].Uid; string orderUid = columns[0].Uid;
            Grid.FilterSettings.Columns.Add(new GridFilterColumn { Field = "CustomerID", Operator = Syncfusion.Blazor.Operator.StartsWith, Predicate = "or",  Value = "VINET", Uid = custUid  });
            Grid.FilterSettings.Columns.Add(new GridFilterColumn { Field = "CustomerID", Operator = Syncfusion.Blazor.Operator.StartsWith, Predicate = "or",  Value = "HANAR", Uid = custUid  });
            Grid.FilterSettings.Columns.Add(new GridFilterColumn { Field = "OrderID",    Operator = Syncfusion.Blazor.Operator.LessThan,   Predicate = "and", Value = 10250,   Uid = orderUid });
            Grid.FilterSettings.Columns.Add(new GridFilterColumn { Field = "OrderID",    Operator = Syncfusion.Blazor.Operator.NotEqual,   Predicate = "and", Value = 10262,   Uid = orderUid });
            Grid.Refresh();
        }
    }
}
```

---

## FilterTemplate (Custom Components)

Replace default filter input with a custom component. Use `FilterByColumnAsync` in the value-change event to trigger filtering.

```razor
<GridColumn Field="ShipCountry" HeaderText="Ship Country">
    <FilterTemplate>
        <SfMultiSelect TItem="string" TValue="string[]" DataSource="@ShipCountryData" Placeholder="Select a country">
            <MultiSelectEvents TItem="string" TValue="string[]" ValueChange="@MultiSelectValueChange"></MultiSelectEvents>
        </SfMultiSelect>
    </FilterTemplate>
</GridColumn>
@code {
    List<string> ShipCountryData = new List<string>() { "France", "Germany", "Brazil", "Belgium" };
    private async Task MultiSelectValueChange(MultiSelectChangeEventArgs<string[]> args)
    {
        if (args.Value == null) await Grid.ClearFilteringAsync();
        else await Grid.FilterByColumnAsync("ShipCountry", "equal", args.Value);
    }
}
```

---

## Filtering Events

| Event | Args Type | Description |
|---|---|---|
| `Filtering` | `FilteringEventArgs` | Before filter applied; `args.Cancel = true` cancels it |
| `Filtered` | `FilteredEventArgs` | After filter applied |
| `FilterDialogOpening` | `FilterDialogOpeningEventArgs` | Before dialog opens (Menu/Excel/CheckBox) |

**`FilteringEventArgs`**: `ColumnName`, `FilterPredicates`, `Cancel`
**`FilteredEventArgs`**: `ColumnName`, `FilterPredicates`
**`FilterDialogOpeningEventArgs`**: `ColumnName`, `FilterOperators`, `FilterChoiceCount`

```razor
<GridEvents TValue="OrderData" Filtering="FilteringHandler" Filtered="FilteredHandler" FilterDialogOpening="FilterDialogOpeningHandler"></GridEvents>
@code {
    void FilteringHandler(FilteringEventArgs args)
    {
        if (args.ColumnName == "ShipCity") args.Cancel = true;
    }
    void FilteredHandler(FilteredEventArgs args)
    {
        var columnName       = args.ColumnName;
        var filterPredicates = args.FilterPredicates;
    }
    void FilterDialogOpeningHandler(FilterDialogOpeningEventArgs args)
    {
        // args.FilterOperators = ...; args.FilterChoiceCount = ...;
    }
}
```

---

## Filter Enum Column

Use `FilterTemplate` with `SfDropDownList` bound to enum values. Apply via `FilterByColumnAsync` in `ValueChange`:

```razor
<GridColumn Field="Type" HeaderText="Type" Type="ColumnType.String" Width="130">
    <FilterTemplate>
        <SfDropDownList Placeholder="Type" ID="Type" Value="@((string)(context as PredicateModel).Value)"
                        DataSource="@FilterDropData" TValue="string" TItem="Data">
            <DropDownListEvents TItem="Data" ValueChange="Change" TValue="string"></DropDownListEvents>
            <DropDownListFieldSettings Value="Type" Text="Type"></DropDownListFieldSettings>
        </SfDropDownList>
    </FilterTemplate>
</GridColumn>
@code {
    List<Data> FilterDropData = new List<Data>
    {
        new Data() { Type = "All" }, new Data() { Type = "Base" },
        new Data() { Type = "Replace" }, new Data() { Type = "Delta" }
    };
    public async Task Change(ChangeEventArgs<string, Data> args)
    {
        if (args.Value == "All") await Grid.ClearFilteringAsync();
        else await Grid.FilterByColumnAsync("Type", "contains", args.Value);
    }
    public class Data { public string Type { get; set; } }
}
```
