# Advanced Filtering — Syncfusion Blazor DataGrid

## Table of Contents
- [Overview](#overview)
- [Enable Advanced Filtering](#enable-advanced-filtering)
- [Initial Filter](#initial-filter)
- [AdvancedFilterRule](#advancedfilterrule)
- [Operators and Values](#operators-and-values)
- [Negation](#negation)
- [Events](#events)
- [Methods](#methods)
- [Working with Column Filtering and Search](#working-with-column-filtering-and-search)
- [Event-driven and Server-side Data](#event-driven-and-server-side-data)
- [State Persistence](#state-persistence)
- [Dialog and Localization](#dialog-and-localization)
- [Troubleshooting](#troubleshooting)
- [Limitations and Best Practices](#limitations-and-best-practices)

---

## Overview

Advanced filtering opens a Query Builder dialog where the user builds one filter expression from conditions and nested condition groups joined by `and` or `or`. Column filtering (filter bar, menu, Excel, checkbox) can only AND one condition set per column; advanced filtering can express rules such as "ship city starts with Be, **or** freight is above 200".

| Item | Value |
|---|---|
| Package | `Syncfusion.Blazor.Grid` **35.2.17 or later** (absent in 35.2.15 and 35.1.x) |
| Grid property | `AllowAdvancedFiltering` (default `false`) |
| Settings component | `<GridAdvancedFilterSettings InitialRule="..." />` |
| Rule type | `Syncfusion.Blazor.Grids.AdvancedFilterRule` |
| Events (`GridEvents`) | `AdvancedFilterOpen`, `AdvancedFiltering`, `AdvancedFiltered` |
| Methods (`SfGrid<T>`) | `OpenAdvancedFilterDialogAsync`, `ApplyAdvancedFilterAsync`, `ClearAdvancedFilterAsync` |
| Toolbar item | `"Filter"` |

The Query Builder ships as a dependency of the Grid package, so no extra package or script is needed.

Choose advanced filtering when users need OR logic across columns, nested groups, or a saved filter they can reopen and edit. Use [column filtering](filtering.md) for quick per-column filters.

---

## Enable Advanced Filtering

Set `AllowAdvancedFiltering="true"` and add the `"Filter"` toolbar item. The button opens the dialog. `AllowFiltering` is not required.

All samples on this page use this model. `GetAllRecords` builds 100 orders; the row counts quoted below come from this data.

```csharp
public class OrderData
{
    private static readonly List<OrderData> Orders = new();

    public int OrderID { get; set; }
    public string CustomerID { get; set; } = string.Empty;
    public string ShipCity { get; set; } = string.Empty;
    public double Freight { get; set; }
    public DateTime OrderDate { get; set; }

    public static List<OrderData> GetAllRecords()
    {
        if (Orders.Count == 0)
        {
            string[] customers = { "VINET", "TOMSP", "HANAR", "VICTE", "SUPRD", "CHOPS", "RICSU", "WELLI" };
            string[] cities = { "Reims", "Münster", "Rio de Janeiro", "Lyon", "Charleroi", "London", "Berlin", "Madrid" };
            Orders.AddRange(Enumerable.Range(1, 100).Select(i => new OrderData
            {
                OrderID = 10247 + i,
                CustomerID = customers[(i - 1) % customers.Length],
                ShipCity = cities[(i - 1) % cities.Length],
                Freight = Math.Round(2.15 * i, 2),
                OrderDate = new DateTime(2024, 1, 1).AddDays(i)
            }));
        }
        return Orders;
    }
}
```

```razor
@using Syncfusion.Blazor.Grids

<SfGrid TValue="OrderData" DataSource="@Orders" AllowPaging="true" AllowAdvancedFiltering="true"
        Toolbar="@(new List<string> { "Filter" })">
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="110" />
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="130" />
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="140" />
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="C2" Width="110" />
        <GridColumn Field="@nameof(OrderData.OrderDate)" HeaderText="Order Date" Format="d" Type="ColumnType.Date" Width="130" />
    </GridColumns>
</SfGrid>

@code {
    private List<OrderData> Orders = OrderData.GetAllRecords();
}
```

The `"Filter"` toolbar item renders only while `AllowAdvancedFiltering` is `true`. Its icon gets the `e-filtered` CSS class while a rule is active, so you can style the active state.

Set `Type` on date and boolean columns. The dialog picks each field's editor from the column type, and the grid converts rule values to that type.

---

## Initial Filter

Set `InitialRule` on `GridAdvancedFilterSettings` to filter the grid on first render. The grid applies it as if the user had pressed Apply, so `AdvancedFiltering` and `AdvancedFiltered` fire, and the dialog opens with the rule loaded.

```razor
@using Syncfusion.Blazor.Grids

<SfGrid TValue="OrderData" DataSource="@Orders" AllowAdvancedFiltering="true"
        Toolbar="@(new List<string> { "Filter" })">
    <GridAdvancedFilterSettings InitialRule="@InitialRule" />
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" />
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" />
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="C2" />
    </GridColumns>
</SfGrid>

@code {
    private List<OrderData> Orders = OrderData.GetAllRecords();

    // Ship city starts with "Be" OR freight above 200: 18 of 100 orders.
    private AdvancedFilterRule InitialRule = new()
    {
        Condition = "or",
        Rules = new List<AdvancedFilterRule>
        {
            new() { Field = nameof(OrderData.ShipCity), Operator = "startswith", Value = "Be" },
            new() { Field = nameof(OrderData.Freight), Operator = "greaterthan", Value = 200 }
        }
    };
}
```

`InitialRule` is read once, on first render. To change the filter later, call `ApplyAdvancedFilterAsync`. Read the active rule from `Grid.AdvancedFilterSettings?.CurrentRule`; the grid updates it when the user applies or clears a rule.

---

## AdvancedFilterRule

A rule is either a **group** (it has `Rules`) or a **leaf** (it has `Field`, `Operator` and `Value`). Groups nest to any depth. A single leaf is a valid rule on its own.

| Property | Type | Description |
|---|---|---|
| `Condition` | `string?` | `"and"` or `"or"`, joining a group's child rules. Missing or any other value means `"and"`. |
| `Rules` | `List<AdvancedFilterRule>?` | Child rules. When set and not empty, `Field`, `Operator` and `Value` on the same rule are ignored. |
| `IsRuleNegated` | `bool?` | Inverts the rule. See [Negation](#negation). |
| `IsLocked` | `bool` | The rule stays active, but the user cannot edit or remove it in the dialog. |
| `Field` | `string?` | Column field of a leaf rule. |
| `Label` | `string?` | Text shown for the field in the dialog instead of the column's `HeaderText`. |
| `Type` | `string?` | Query Builder field type, such as `"String"`, `"Number"`, `"Date"` or `"Boolean"`. The grid filters with the column type, not this value. |
| `RuleId` | `string?` | Identifier the Query Builder assigns to a rule. You do not need to set it. |
| `Operator` | `string?` | Comparison operator of a leaf. See [Operators and Values](#operators-and-values). |
| `Value` | `object?` | Comparison value. Use `null` for unary operators and a collection for `in`, `notin`, `between` and `notbetween`. |

Nested rule: freight above 100 **and** (ship city is Berlin **or** Reims). It returns 14 orders.

```csharp
var rule = new AdvancedFilterRule
{
    Condition = "and",
    Rules = new()
    {
        new() { Field = "Freight", Operator = "greaterthan", Value = 100 },
        new()
        {
            Condition = "or",
            Rules = new()
            {
                new() { Field = "ShipCity", Operator = "equal", Value = "Berlin" },
                new() { Field = "ShipCity", Operator = "equal", Value = "Reims" }
            }
        }
    }
};
await Grid.ApplyAdvancedFilterAsync(rule);
```

---

## Operators and Values

The dialog offers nine operators for every field: `equal`, `notequal`, `greaterthan`, `greaterthanorequal`, `lessthan`, `lessthanorequal`, `contains`, `startswith` and `endswith`. Rules set in code (`InitialRule`, `ApplyAdvancedFilterAsync`) accept more:

| Operator | Value | Works with `DataSource` (35.2.17) |
|---|---|---|
| `equal`, `notequal` | single value | Yes |
| `greaterthan`, `greaterthanorequal`, `lessthan`, `lessthanorequal` | single value | Yes |
| `contains`, `doesnotcontain`, `startswith`, `doesnotstartwith`, `endswith`, `doesnotendwith` | text | Yes |
| `like`, `wildcard` | pattern, such as `"%IN%"` | Yes |
| `isnull`, `isnotnull`, `isempty`, `isnotempty` | none (`Value` is ignored) | Yes |
| `in`, `notin` | collection, such as `new[] { "VINET", "WELLI" }` | **No: the grid shows no rows** |
| `between`, `notbetween` | collection of two values: `new[] { low, high }` | **No: the grid shows no rows** |

With a local `DataSource`, the in-memory evaluator in 35.2.17 does not support `in`, `notin`, `between` or `notbetween`. The filter applies, `AdvancedFiltered` fires, and the grid shows an empty result. Write them as groups instead:

| Instead of | Write |
|---|---|
| `CustomerID in [VINET, WELLI]` | `or` group of `equal` rules |
| `CustomerID notin [VINET]` | `and` group of `notequal` rules |
| `Freight between [10, 20]` | `and` group of `greaterthanorequal 10` and `lessthanorequal 20` |
| `Freight notbetween [10, 20]` | `or` group of `lessthan 10` and `greaterthan 20` |

With `OnDataLoad`, your handler receives these operators and can expand them; see [Event-driven and Server-side Data](#event-driven-and-server-side-data).

The grid normalizes each leaf before filtering:

- **Operator aliases.** It accepts case-insensitive aliases and maps them to the names above. For example, `eq` and `equals` become `equal`, `ne` becomes `notequal`, `gt`/`ge`/`lt`/`le` become the comparison names, `notcontains` becomes `doesnotcontain`, and `null`/`notnull`/`empty`/`notempty` become the null and empty checks. Unknown operators pass through unchanged.
- **Value types.** It converts `Value` to the column's type, so `Value = "100"` on a `double` column compares as the number 100, and `"2024-03-01"` on a date column compares as a date. An empty string on a non-string column becomes `null`.
- **Case.** Text operators and `equal`/`notequal` on string columns ignore case: `CustomerID equal "vinet"` matches `VINET`.
- **Unknown fields.** A `Field` that matches no grid column is not converted. With the sample data it returns no rows.

Verified with the sample data: `OrderDate greaterthan "2024-03-01"` returns 40 orders, `Freight gt 150` returns 31, and `CustomerID like "%IN%"` returns 13.

---

## Negation

`IsRuleNegated = true` inverts a rule. The grid does not wrap it in a NOT; it rewrites the rule:

- **Groups.** It swaps `and` and `or` and negates every child (De Morgan's laws). `NOT (Berlin or Reims)` becomes `not Berlin and not Reims` (75 orders).
- **Leaves.** It replaces the operator with its opposite: `equal`↔`notequal`, `greaterthan`↔`lessthanorequal`, `greaterthanorequal`↔`lessthan`, `contains`↔`doesnotcontain`, `startswith`↔`doesnotstartwith`, `endswith`↔`doesnotendwith`, `in`↔`notin`, `between`↔`notbetween`, `isnull`↔`isnotnull`, `isempty`↔`isnotempty`.

```csharp
// Orders not shipped to Berlin or Reims: 75 of 100.
await Grid.ApplyAdvancedFilterAsync(new AdvancedFilterRule
{
    Condition = "or",
    IsRuleNegated = true,
    Rules = new()
    {
        new() { Field = "ShipCity", Operator = "equal", Value = "Berlin" },
        new() { Field = "ShipCity", Operator = "equal", Value = "Reims" }
    }
});
```

`like` and `wildcard` have no opposite. Negating them throws `NotSupportedException` ("The advanced filter operator 'like' cannot be negated.") from `ApplyAdvancedFilterAsync`.

---

## Events

All three events are on `GridEvents<TValue>` and use non-generic argument types.

| Event | Args | Cancelable | Raised |
|---|---|---|---|
| `AdvancedFilterOpen` | `AdvancedFilterOpenEventArgs` | Yes (`Cancel`) | Before the dialog opens, from the toolbar or `OpenAdvancedFilterDialogAsync` |
| `AdvancedFiltering` | `AdvancedFilteringEventArgs` | Yes (`Cancel`) | Before a rule is applied or cleared; `IsClear` tells which |
| `AdvancedFiltered` | `AdvancedFilteredEventArgs` | No | After the rule is applied or cleared and the data has reloaded |

Every args type has `Filter` (the `AdvancedFilterRule`), `Dialog` and `QueryBuilder` (both typed `object?`).

- In `AdvancedFiltering`, `Filter` is the rule being applied, or the active rule when `IsClear` is `true`.
- In `AdvancedFiltered`, `Filter` is the applied rule, or `null` after a clear.
- In `AdvancedFilterOpen`, `Filter` is the current rule. `QueryBuilder` is `null` the first time the dialog opens, because the Query Builder has not rendered yet.

Column filter events (`Filtering`, `Filtered`) do not fire for advanced filter operations.

This sample shows the active rule as text, and blocks clearing so the user must replace the filter rather than remove it:

```razor
@using Syncfusion.Blazor.Grids
@using System.Collections

<p class="active-filter">Active filter: @ActiveFilter</p>

<SfGrid TValue="OrderData" DataSource="@Orders" AllowAdvancedFiltering="true"
        Toolbar="@(new List<string> { "Filter" })">
    <GridEvents TValue="OrderData"
                AdvancedFilterOpen="OnAdvancedFilterOpen"
                AdvancedFiltering="OnAdvancedFiltering"
                AdvancedFiltered="OnAdvancedFiltered" />
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" />
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" />
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="C2" />
    </GridColumns>
</SfGrid>

@code {
    private List<OrderData> Orders = OrderData.GetAllRecords();
    private string ActiveFilter = "none";

    private void OnAdvancedFilterOpen(AdvancedFilterOpenEventArgs args)
    {
        // Set args.Cancel = true to keep the dialog closed, for example for read-only users.
    }

    private void OnAdvancedFiltering(AdvancedFilteringEventArgs args)
    {
        if (args.IsClear)
        {
            args.Cancel = true;
        }
    }

    private void OnAdvancedFiltered(AdvancedFilteredEventArgs args)
    {
        ActiveFilter = args.Filter is null ? "none" : Describe(args.Filter);
    }

    private static string Describe(AdvancedFilterRule rule)
    {
        if (rule.Rules?.Count > 0)
        {
            string group = "(" + string.Join($" {rule.Condition ?? "and"} ", rule.Rules.Select(Describe)) + ")";
            return rule.IsRuleNegated == true ? "not " + group : group;
        }
        string value = rule.Value is IEnumerable list and not string
            ? "[" + string.Join(", ", list.Cast<object>()) + "]"
            : rule.Value?.ToString() ?? "";
        return $"{rule.Field} {rule.Operator} {value}".TrimEnd();
    }
}
```

Applying the rule `ShipCity startswith Be` or `Freight greaterthan 200` shows `Active filter: (ShipCity startswith Be or Freight greaterthan 200)`.

Cancel behaviour in 35.2.17:

| Cancelled | Data | `AdvancedFilterSettings.CurrentRule` | `AdvancedFiltered` |
|---|---|---|---|
| Apply (`IsClear = false`) | Unchanged | Set to the cancelled rule | Not raised |
| Clear (`IsClear = true`) | Stays filtered | Set to `null` | Not raised |

Because `CurrentRule` changes even when the operation is cancelled, track the applied rule yourself in `AdvancedFiltered` if you need it to match the data. The dialog closes after Apply whether or not the operation was cancelled, so tell the user why nothing changed.

---

## Methods

| Method | Description |
|---|---|
| `OpenAdvancedFilterDialogAsync()` | Opens the dialog. Raises `AdvancedFilterOpen`. |
| `ApplyAdvancedFilterAsync(AdvancedFilterRule rule)` | Replaces the active rule, reloads data. Raises `AdvancedFiltering` and `AdvancedFiltered`. Throws `ArgumentNullException` for `null`. |
| `ClearAdvancedFilterAsync()` | Removes the active rule and reloads data. Raises the events with `IsClear = true` only when a rule is active. |

All three do nothing while `AllowAdvancedFiltering` is `false`.

```razor
@using Syncfusion.Blazor.Grids

<button class="open" @onclick="OpenFilter">Open Advanced Filter</button>
<button class="apply" @onclick="ApplyPreset">Berlin or Reims, freight above 100</button>
<button class="clear" @onclick="ClearFilter">Clear filter</button>

<SfGrid @ref="Grid" TValue="OrderData" DataSource="@Orders" AllowAdvancedFiltering="true"
        Toolbar="@(new List<string> { "Filter" })">
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" />
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" />
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="C2" />
    </GridColumns>
</SfGrid>

@code {
    private SfGrid<OrderData>? Grid;
    private List<OrderData> Orders = OrderData.GetAllRecords();

    private async Task OpenFilter()
    {
        if (Grid is not null) await Grid.OpenAdvancedFilterDialogAsync();
    }

    // 14 orders. The user can open the dialog and edit this rule.
    private async Task ApplyPreset()
    {
        if (Grid is null) return;
        await Grid.ApplyAdvancedFilterAsync(new AdvancedFilterRule
        {
            Condition = "and",
            Rules = new()
            {
                new() { Field = nameof(OrderData.Freight), Operator = "greaterthan", Value = 100 },
                new()
                {
                    Condition = "or",
                    Rules = new()
                    {
                        new() { Field = nameof(OrderData.ShipCity), Operator = "equal", Value = "Berlin" },
                        new() { Field = nameof(OrderData.ShipCity), Operator = "equal", Value = "Reims" }
                    }
                }
            }
        });
    }

    private async Task ClearFilter()
    {
        if (Grid is not null) await Grid.ClearAdvancedFilterAsync();
    }
}
```

Use `ClearAdvancedFilterAsync` to remove a filter. Applying a group with no usable rules (for example `new AdvancedFilterRule { Rules = new() }`) leaves the previous filter on the data. The dialog's Apply button handles this case itself: it clears when the user removes every condition.

---

## Working with Column Filtering and Search

Advanced filtering can be combined with `AllowFiltering` and the search box. The grid ANDs the advanced rule with the column filters and the search.

```razor
<SfGrid @ref="Grid" TValue="OrderData" DataSource="@Orders" AllowFiltering="true" AllowAdvancedFiltering="true"
        Toolbar="@(new List<string> { "Filter", "Search" })">
    ...
</SfGrid>
```

With the advanced rule `Freight gt 150` (31 orders), `FilterByColumnAsync("CustomerID", "equal", "VINET")` leaves 4 orders.

The two filters are cleared separately. `ClearFilteringAsync()` clears column filters only; the advanced rule stays. To reset everything:

```csharp
await Grid.ClearFilteringAsync();
await Grid.ClearAdvancedFilterAsync();
```

---

## Event-driven and Server-side Data

With [event-driven data binding](event-driven-data-binding.md), the advanced rule arrives in `args.Request.Filter` as `FilterRequest` predicates, already normalized and negated. Your handler filters the data; the grid does not.

The shape of `Request.Filter` depends on what is active:

| Active filters | `Request.Filter` |
|---|---|
| One advanced leaf rule | One leaf `FilterRequest` at the top (`IsComplex = false`) |
| Advanced group | One complex node with the group's `Condition` (`"or"` stays `"or"`) |
| Column filters and advanced rule | One `"and"` node: first child holds the column filters, second the advanced rule |

Captured requests for `ShipCity startswith Be or Freight greaterthan 200`, then after adding the column filter `CustomerID equal RICSU`:

```json
[{ "isComplex": true, "condition": "or", "predicates": [
    { "field": "ShipCity", "operator": "startswith", "value": "Be", "ignoreCase": true },
    { "field": "Freight", "operator": "greaterthan", "value": 200, "ignoreCase": false } ] }]

[{ "isComplex": true, "condition": "and", "predicates": [
    { "isComplex": true, "condition": "and", "predicates": [
        { "field": "CustomerID", "operator": "equal", "value": "RICSU", "ignoreCase": true } ] },
    { "isComplex": true, "condition": "or", "predicates": [
        { "field": "ShipCity", "operator": "startswith", "value": "Be", "ignoreCase": true },
        { "field": "Freight", "operator": "greaterthan", "value": 200, "ignoreCase": false } ] } ] }]
```

The recursive `ToWhereFilter` mapping and `DataOperations.PerformFiltering` call in [event-driven-data-binding.md](event-driven-data-binding.md#filtering-1) handle all three shapes. A handler that assumes the top item is always complex will miss a single leaf rule.

`DataOperations.PerformFiltering` does not evaluate `in`, `notin`, `between` or `notbetween`. Expand them before you call it. In `in`, `notin`, `between` and `notbetween` predicates, `Value` is a list inside the app and a JSON array (`JsonElement`) after a round trip to an API; this helper handles both:

```csharp
using System.Collections;
using System.Text.Json;
using Syncfusion.Blazor.Grids;

public static class MultiValueFilters
{
    // DataOperations does not evaluate in, notin, between or notbetween.
    // Rewrite them into equal / comparison predicates it does evaluate.
    public static FilterRequest Expand(FilterRequest f)
    {
        if (f.IsComplex)
        {
            return new FilterRequest
            {
                IsComplex = true,
                Condition = f.Condition,
                Predicates = f.Predicates?.Select(Expand).ToList()
            };
        }

        List<object?> values = f.Value switch
        {
            JsonElement { ValueKind: JsonValueKind.Array } json => json.EnumerateArray().Select(v => (object?)v).ToList(),
            IEnumerable list and not string => list.Cast<object?>().ToList(),
            _ => new List<object?> { f.Value }
        };
        FilterRequest Leaf(string op, object? value) => new()
        {
            Field = f.Field, Operator = op, Value = value, IgnoreCase = f.IgnoreCase, IgnoreAccent = f.IgnoreAccent
        };
        FilterRequest Group(string condition, IEnumerable<FilterRequest> rules) => new()
        {
            IsComplex = true, Condition = condition, Predicates = rules.ToList()
        };

        return f.Operator switch
        {
            "in" => Group("or", values.Select(v => Leaf("equal", v))),
            "notin" => Group("and", values.Select(v => Leaf("notequal", v))),
            "between" when values.Count == 2 => Group("and", new[] { Leaf("greaterthanorequal", values[0]), Leaf("lessthanorequal", values[1]) }),
            "notbetween" when values.Count == 2 => Group("or", new[] { Leaf("lessthan", values[0]), Leaf("greaterthan", values[1]) }),
            "between" or "notbetween" => throw new ArgumentException($"'{f.Operator}' on '{f.Field}' needs two values."),
            _ => f
        };
    }
}
```

Call it at the start of the handler, then filter as usual:

```csharp
private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
{
    if (args.Request.Filter != null)
    {
        args.Request.Filter = args.Request.Filter.Select(MultiValueFilters.Expand).ToList();
    }
    var (result, count, aggregates) = Service.GetOrders(args.Request);
    args.Result = result;
    args.Count = count;
    args.AggregatesResult = aggregates;
    return Task.CompletedTask;
}
```

Verified through `OnDataLoad` with the sample service: `CustomerID in [VINET, WELLI]` returns 25, `notin [VINET]` 87, `OrderID between [10250, 10259]` 10, `notbetween` 90, and a negated `in` group 75.

Advanced rules can name any column and use more operators than the dialog offers, and a crafted request can contain anything. Validate every `Field` and `Operator` in the predicate tree against an allowlist before you build a database query, as the repository sample in [event-driven-data-binding.md](event-driven-data-binding.md) does for fields. Reject unknown operators with an error rather than ignoring them.

Other adaptors (`UrlAdaptor`, `WebApiAdaptor`, `ODataV4Adaptor`, `CustomAdaptor`) receive the advanced rule as part of the query's `where` predicates. How each one serializes `in` and `between` was not verified; test them before you rely on them.

---

## State Persistence

With `EnablePersistence="true"` (and an `ID`), the grid saves the active rule under the `advancedFilterRule` key of the persisted state and restores it on reload. `GetPersistDataAsync` and `SetPersistDataAsync` include it too:

```json
"advancedFilterRule": { "IsLocked": false, "Field": "Freight", "Operator": "gt", "Value": 150 }
```

The rule is saved as it was applied: aliases such as `gt` are not normalized in the saved state. A restored rule filters the data again (31 orders in this example). See [state-management.md](state-management.md).

---

## Dialog and Localization

- The dialog title is "Advanced Filter", with Apply and Cancel buttons. Its default width is `min(820px, calc(100vw - 32px))`. It renders with the CSS class `e-advanced-filter-dialog` and the ID `{GridID}_advancedFilterDialog`.
- It lists every grid column that has a `Field`, including hidden columns and columns with `AllowFiltering="false"`. The label is the rule's `Label`, otherwise the column's `HeaderText`, otherwise the field name.
- The editor type follows the column type: numbers for `Integer`, `Long`, `Double` and `Decimal`; a date picker for `Date` and `DateTime`; a boolean editor for `Boolean`; text otherwise.

Localize the text with these keys in your `ISyncfusionStringLocalizer` resource:

| Key | Default |
|---|---|
| `Grid_AdvancedFilter` | Advanced Filter (dialog title) |
| `Grid_Apply` | Apply |
| `Grid_CancelButton` | Cancel |
| `Grid_Filter` | Filter (toolbar item) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No "Filter" button in the toolbar | `AllowAdvancedFiltering` is `false`, or `"Filter"` is missing from `Toolbar` | Set both. |
| `AllowAdvancedFiltering` or `AdvancedFilterRule` not found | Package older than 35.2.17 | Update `Syncfusion.Blazor.Grid` (and the theme) to 35.2.17 or later. |
| `ApplyAdvancedFilterAsync` does nothing | `AllowAdvancedFiltering` is `false` | Enable it. The method returns without filtering. |
| Grid shows no rows with `in`, `notin`, `between` or `notbetween` | The local evaluator does not support them (35.2.17) | Use `or`/`and` groups; with `OnDataLoad`, expand them with `MultiValueFilters.Expand`. |
| Grid shows no rows for a valid-looking rule | `Field` does not match a column `Field` (case matters), or the column type is wrong for the value | Use `nameof(...)`; set `Type` on date columns. |
| `NotSupportedException: ... cannot be negated` | `IsRuleNegated` on a rule that contains `like` or `wildcard` | Rewrite the condition without negation. |
| Filter stays after `ClearFilteringAsync()` | That method clears column filters only | Also call `ClearAdvancedFilterAsync()`. |
| Old filter stays after applying an empty group | An empty rule is ignored | Call `ClearAdvancedFilterAsync()`. |
| `CurrentRule` does not match the data | An apply or clear was cancelled in `AdvancedFiltering` | Track the applied rule in `AdvancedFiltered`. |
| `OnDataLoad` handler misses a single advanced rule | Handler expects a complex node at the top of `Request.Filter` | Walk the tree recursively from each top item. |
| `args.QueryBuilder` is `null` in `AdvancedFilterOpen` | The Query Builder has not rendered on the first open | Do not rely on it in the first open; the grid sets it once the dialog has rendered. |
| Column `Filtering` handler does not run for advanced filters | Advanced filtering has its own events | Handle `AdvancedFiltering` / `AdvancedFiltered`. |

---

## Limitations and Best Practices

### Limitations

- Requires 35.2.17 or later.
- The dialog offers nine operators for every field type; `in`, `between`, the negated text operators and the null checks are available only from code.
- With a local `DataSource`, `in`, `notin`, `between` and `notbetween` return no rows in 35.2.17.
- `like` and `wildcard` cannot be negated.
- `InitialRule` is applied once; changing the parameter later does not re-filter.
- Cancelling in `AdvancedFiltering` still updates `CurrentRule`.

### Best practices

- Use `nameof(Model.Property)` for `Field`, and set `Type` on date and boolean columns so values convert correctly.
- Prefer groups of supported operators over `in` and `between` when the grid filters local data.
- Give persisted or user-saved rules an upgrade path: rules name fields, so renaming a property breaks saved filters.
- In `OnDataLoad` or API handlers, validate fields and operators in the whole predicate tree, and enforce authorization on the server. The browser can send any rule.
- Provide a single "Reset filters" action that calls both `ClearFilteringAsync` and `ClearAdvancedFilterAsync` when the grid also uses column filters.
