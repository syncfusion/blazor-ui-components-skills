# Event-Driven Data Binding (Server Data Binding) — Syncfusion Blazor DataGrid

The grid asks your code for data through the `OnDataLoad` event instead of reading a `DataSource` or calling a data adaptor. Your handler reads the request, fetches the matching records from any source, and hands them back.

**Event:** `GridEvents.OnDataLoad` (`EventCallback<GridLoadEventArgs<TValue>>`)  
**Request type:** `DataRequest` (`args.Request`)  
**Response properties:** `args.Result`, `args.Count`, `args.AggregatesResult`  
**Namespaces:** `Syncfusion.Blazor.Grids` (request and response types); `Syncfusion.Blazor.Data` (`DataUtil`, `Sort`, `WhereFilter`, `SearchFilter`, `Aggregate`, `Group<T>`) and `Syncfusion.Blazor` (`DataOperations`) for the optional helpers  
**Available from:** `Syncfusion.Blazor.Grid` 35.1.37. The samples here were compiled and run against 35.2.17.

## Table of Contents
1. [Feature Overview](#feature-overview)
2. [Core Concepts](#core-concepts)
3. [Request Processing](#request-processing)
4. [Response Contract](#response-contract)
5. [Handling Each Data Operation](#handling-each-data-operation)
6. [Complete Sample: All Read Operations](#complete-sample-all-read-operations)
7. [CRUD Operations](#crud-operations)
8. [Batch Editing](#batch-editing)
9. [Integration Patterns](#integration-patterns)
10. [Troubleshooting](#troubleshooting)
11. [Limitations and Best Practices](#limitations-and-best-practices)

---

## Feature Overview

### What event-driven data binding is

You attach a handler to `OnDataLoad` inside `<GridEvents>`. Each time the grid needs rows, it builds a `DataRequest` that describes its current state (page, sort, filters, search, groups, aggregates) and raises the event. The handler queries a database, API, repository or in-memory list, then sets `args.Result` and `args.Count`. The grid renders what you return; it does not sort, filter or page the data itself.

When `OnDataLoad` has a handler, the grid uses it for data retrieval and ignores any `DataSource` or `<SfDataManager>` you also configured.

### When to use it

- **REST API integration**: call an API that needs custom headers, tokens or its own paging contract.
- **Server-side operations**: run filtering, sorting and searching in the database so large tables are never loaded into memory.
- **Large datasets**: return only the current page plus a total count.
- **Repository or service layer**: keep data access in an injected service instead of an adaptor class.
- **Custom business logic**: apply authorization, caching, validation or computed values before rows reach the grid.

### How it differs from other binding methods

| | Local binding (`DataSource`) | DataManager binding (`<SfDataManager>` + adaptor) | Event-driven binding (`OnDataLoad`) |
|---|---|---|---|
| Who runs sort, filter, page | The grid, in memory | The adaptor and the server it calls | Your handler |
| Request format | None | `DataManagerRequest` or a protocol (OData query string, Web API query string, UrlAdaptor POST body) | Typed `DataRequest` object |
| Where the data code lives | The component | Server endpoint, or a `DataAdaptor` subclass for `CustomAdaptor` | A method in the component (usually calling an injected service) |
| Data loaded | All records up front | Current page per request | Current page per request |
| CRUD persistence | Grid updates the bound list | Adaptor URLs or `Insert`/`Update`/`Remove`/`BatchUpdate` overrides | Your `RowUpdating`, `RowDeleting`, `OnBatchSave` handlers |
| Response shape | — | `{ result, count }`, `{ Items, Count }` or `DataResult` | `args.Result`, `args.Count`, `args.AggregatesResult` |

Compared with `CustomAdaptor` ([custom-adaptor.md](custom-adaptor.md)), which also gives full control: `CustomAdaptor` needs a class that derives from `DataAdaptor` and an `<SfDataManager>` tag, and its `Read` method receives a `DataManagerRequest`. `OnDataLoad` needs neither. The handler is an ordinary component method, so it can use component state and injected services directly.

### Typical enterprise use cases

- Order, ticket or audit-log grids over tables with millions of rows, paged and filtered in SQL.
- Grids over an internal REST or gRPC service that enforces per-user authorization.
- Multi-tenant apps that add a tenant filter on the server to every request.
- Dashboards that compute totals in the database and show them in footer aggregates.

---

## Core Concepts

### Grid data request lifecycle

1. The grid initializes, or the user (or your code) triggers a data action: page change, virtual scroll, sort, filter, search, group, expand of a lazy-loaded group, refresh, save of an edit, or export.
2. The grid builds a `DataRequest` from its current state.
3. The grid raises `OnDataLoad` with a new `GridLoadEventArgs<TValue>` whose `Request` holds that `DataRequest`.
4. Your handler processes the request and sets `Result`, `Count` and, when aggregates are configured, `AggregatesResult`.
5. The grid renders the rows, the pager (from `Count`), group captions and footer aggregates.

The handler can be synchronous (return `Task.CompletedTask`) or `async`. The grid waits for the returned task before it renders.

### Event-driven architecture

The grid owns the UI state; your code owns the data. The grid never keeps a full copy of the data and never writes to your data store. Every operation becomes a new request, and every request is self-contained: it describes the complete current state, not a change from the previous request. A handler therefore needs no memory of earlier calls.

### Server-side processing

The handler should apply operations in this order:

1. **Search** and **filter**: decide which records match.
2. **Sort** the matching records.
3. **Count** the matching records and compute **aggregates**, before paging.
4. **Page** with `Skip` and `Take`.
5. **Group** the page into the hierarchy the grid renders.

Counting or aggregating after step 4 gives the page total instead of the full total.

### Paging

`Skip` is the zero-based offset and `Take` is the page size (or the virtual-scroll block size). The grid computes the page count from `args.Count`. With `PageSize="5"`, page 3 arrives as `Skip = 10`, `Take = 5`.

`Take` is `0` when the grid wants every matching record, for example during Excel export. Apply `Skip` and `Take` only when they are greater than `0`; an unconditional `.Take(0)` returns no rows.

### Sorting

`Request.Sort` is a list of `SortRequest` (`Name`, `Direction`). `Direction` is `"ascending"` or `"descending"`. With multi-column sorting the list is in priority order: the first item is the primary sort. `Sort` is `null` when no sort is applied.

### Filtering

`Request.Filter` is a list of `FilterRequest`. The grid wraps column conditions in one complex predicate: the top item has `IsComplex = true`, `Condition = "and"` and one child in `Predicates` per condition. Each child carries `Field`, `Operator` (lowercase, such as `startswith` or `greaterthan`), `Value`, `IgnoreCase` and `IgnoreAccent`. Children can themselves be complex, so walk `Predicates` recursively. `Filter` is `null` when no filter is active.

An [advanced filter](advanced-filtering.md#event-driven-and-server-side-data) rule changes the shape. A single advanced leaf arrives as a leaf at the top, an advanced group keeps its own `Condition` (`"or"` stays `"or"`), and column filters plus an advanced rule arrive as one `"and"` node with both as children. Never assume the top item is complex. Advanced rules can also use `in`, `notin`, `between` and `notbetween`, whose `Value` is a collection.

### Searching

`Request.Search` is a list of `SearchRequest`. Each item has `Key` (the search text), `Fields` (the columns to search), `Operator` (default `contains`), `IgnoreCase` and `IgnoreAccent`. A record matches when any listed field matches the key. `Search` is `null` when the search box is empty.

### Grouping

`Request.Group` is a list of field names in grouping order, such as `["ShipCity"]` or `["Category", "Status"]` for nested groups. The grid also adds a sort on each grouped field to `Request.Sort`. `args.Result` must contain group objects (`Group<TValue>`), not flat records; `DataUtil.Group<T>` builds them. Group the page after paging, so captions count the records in the returned page.

### Aggregates

`Request.Aggregates` is a list of `AggregateRequest` (`Field`, `Type`), one per `GridAggregateColumn`. `Type` arrives in Pascal case, for example `"Sum"`. Return the values in `args.AggregatesResult` with keys in the form `"{Field} - {type in lowercase}"`, for example `"Freight - sum"`. The footer shows `0` for a missing key. `DataUtil.PerformAggregation` produces this key format.

### Virtual scrolling

With `EnableVirtualization`, the grid raises `OnDataLoad` for each block of rows the viewport needs, and the request carries the block in `Skip` and `Take`. Blocks are not aligned to pages. In a test with 12 visible rows, the first request was `Skip = 0, Take = 24`, and scrolling to row 36 sent `Skip = 24, Take = 48`. `Count` must be the full number of matching records, because the grid sizes the scrollbar from it. The handler is the same one you write for paging; see [Virtual scrolling](#virtual-scrolling-1).

### Lazy-load grouping

With `GridGroupSettings EnableLazyLoading="true"`, the grid first shows collapsed group captions and loads a group's rows only when the user expands it. Each step is an ordinary `OnDataLoad` request:

| Step | What the request contains | What to return |
|---|---|---|
| Initial load, or any sort, filter or search | `Group` lists all grouped fields; `Sort` includes them; `Skip = 0`, `Take = 0` | Captions for the first field in `Group` only: `DataUtil.Group<T>(..., isLazyLoad: true)`. `Count` = number of captions. |
| Expand a caption that has sub-groups | `Filter` adds `field equal key` for each parent caption; `Group` lists the remaining fields | Captions for the first remaining field, built the same way. |
| Expand an innermost caption | `Filter` adds `field equal key` for every level; `Group` is `null` | The matching records, as a flat list of `TValue`. |

The grid places the returned rows under the expanded caption. It pages through the captions and expanded rows itself, so changing pages raises no new request. Collapsing a group raises no request either.

`DataRequest` has no lazy-load flag, so the handler cannot tell from the request alone whether captions or full groups are wanted. Your component knows, because it set `EnableLazyLoading`; pass that to the service. See [Lazy-load grouping](#lazy-load-grouping-1).

### Infinite scrolling

The `OnDataLoad` documentation does not describe infinite scrolling. Verify it in your app before you rely on it.

### State synchronization

- The grid keeps the UI state (current page, sort, filters, search text, groups). The request mirrors it, so your handler must not store its own copy of that state.
- After an add, edit or delete is saved, the grid raises `OnDataLoad` again so the view reflects the change. Your save handler must persist the change first.
- When data changes outside the grid (another user, a background job, a SignalR message), call `await Grid.Refresh();`. It raises `OnDataLoad` once with the current state.

---

## Request Processing

### `DataRequest` properties

| Property | Type | JSON name | Meaning | When empty |
|---|---|---|---|---|
| `Skip` | `int` | `skip` | Records to skip from the start | `0` |
| `Take` | `int` | `take` | Records to return (page size, or virtual-scroll block size) | `0` = return all matching records (export, lazy-load grouping) |
| `Sort` | `List<SortRequest>?` | `sort` | Sort fields in priority order | `null` |
| `Filter` | `List<FilterRequest>?` | `where` | Filter predicates | `null` |
| `Search` | `List<SearchRequest>?` | `search` | Search text and fields | `null` |
| `Group` | `List<string>?` | `group` | Grouped field names, outermost first | `null` |
| `Aggregates` | `List<AggregateRequest>?` | `aggregates` | Aggregates to compute | `null` |
| `Select` | `List<string>?` | `select` | Fields to return | `null` = all fields |
| `Expand` | `List<string>?` | `expand` | Related entities to include | `null` |

The JSON names come from `[JsonPropertyName]` attributes, so `System.Text.Json` serializes a `DataRequest` into a compact payload you can post to an API.

### Nested request types

| Type | Properties |
|---|---|
| `SortRequest` | `Name`, `Direction` (`"ascending"` / `"descending"`), `Comparer` |
| `FilterRequest` | `Field`, `Operator`, `Value` (`object?`), `Condition` (`"and"` / `"or"`), `IsComplex`, `Predicates` (`List<FilterRequest>?`), `IgnoreCase`, `IgnoreAccent`. Methods: `And(...)`, `Or(...)` |
| `SearchRequest` | `Key`, `Fields` (`List<string>?`), `Operator`, `IgnoreCase`, `IgnoreAccent` |
| `AggregateRequest` | `Field`, `Type` (`Sum`, `Average`, `Min`, `Max`, `Count`, ...) |

> The debugger also shows a `ColumnType` value on `FilterRequest`. It is internal and not part of the public API; do not reference it in code.

### Example payloads

These payloads were captured from a grid with `PageSize="5"`, a `Freight` sum aggregate, and the actions noted.

Filter `CustomerID` starts with `vi`, then `Freight` greater than `150`, sorted by `Freight` descending:

```json
{
  "skip": 0,
  "take": 5,
  "where": [
    {
      "field": null, "operator": null, "value": null,
      "isComplex": true, "condition": "and",
      "predicates": [
        { "field": "CustomerID", "operator": "startswith",  "value": "vi", "ignoreCase": true, "ignoreAccent": false, "isComplex": false, "condition": null, "predicates": null },
        { "field": "Freight",    "operator": "greaterthan", "value": 150,  "ignoreCase": true, "ignoreAccent": false, "isComplex": false, "condition": null, "predicates": null }
      ]
    }
  ],
  "sort": [ { "name": "Freight", "direction": "descending", "comparer": null } ],
  "group": null,
  "select": null,
  "expand": null,
  "search": null,
  "aggregates": [ { "field": "Freight", "type": "Sum" } ]
}
```

Toolbar search for `reims`:

```json
"search": [ { "fields": ["OrderID", "CustomerID", "ShipCity", "Freight", "OrderDate"], "key": "reims", "operator": "contains", "ignoreCase": true, "ignoreAccent": false } ]
```

Group by `ShipCity` (the grid adds the matching sort):

```json
"group": ["ShipCity"],
"sort":  [ { "name": "ShipCity", "direction": "ascending", "comparer": null } ]
```

### Filter values

Inside the Blazor app, `FilterRequest.Value` holds a typed value (`string`, `double`, `DateTime`, ...). After a JSON round trip to an API it becomes a `JsonElement`. Convert it to the column type before you build a database query by hand. The `DataOperations` helpers shown below accept both forms.

---

## Response Contract

| Property | Type | Set it to |
|---|---|---|
| `Result` | `IEnumerable?` | The records for this request, as `TValue` instances. When grouped, the `Group<TValue>` hierarchy. |
| `Count` | `int` | The total number of records that match the filter and search, ignoring `Skip`/`Take`. For the caption request in lazy-load grouping, the number of captions. |
| `AggregatesResult` | `IDictionary<string, object>?` | Aggregate values keyed `"{Field} - {type}"`, for example `"Freight - sum"`. Compute them over all matching records. |

Rules:

- A `null` `Result` renders an empty grid; it does not throw.
- Return `TValue` objects. Do not project to anonymous types or DTOs even when `Request.Select` is set. The grid is typed to `TValue`, and parts of it (such as the Excel and CheckBox filter value lists) skip items of other types.
- `Count` drives the pager and the virtual scrollbar. Setting it to the page size disables paging past page 1.

---

## Handling Each Data Operation

All snippets use this model.

```csharp
public class OrderData
{
    public int OrderID { get; set; }
    public string CustomerID { get; set; } = string.Empty;
    public string ShipCity { get; set; } = string.Empty;
    public double Freight { get; set; }
    public DateTime OrderDate { get; set; }
}
```

### Paging

```razor
@using Syncfusion.Blazor.Grids

<SfGrid TValue="OrderData" AllowPaging="true">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest"></GridEvents>
    <GridPageSettings PageSize="5"></GridPageSettings>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" TextAlign="TextAlign.Right" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="150"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private List<OrderData> GridData { get; set; } = new();

    protected override void OnInitialized()
    {
        GridData = Enumerable.Range(1, 100).Select(i => new OrderData
        {
            OrderID = 10247 + i,
            CustomerID = new[] { "VINET", "TOMSP", "HANAR", "VICTE" }[i % 4],
            ShipCity = new[] { "Reims", "Münster", "Lyon", "Berlin" }[i % 4]
        }).ToList();
    }

    private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        IEnumerable<OrderData> data = GridData;
        args.Count = data.Count();              // total before paging
        if (args.Request.Skip > 0) data = data.Skip(args.Request.Skip);
        if (args.Request.Take > 0) data = data.Take(args.Request.Take);
        args.Result = data.ToList();
        return Task.CompletedTask;
    }
}
```

### Sorting

Apply every `SortRequest` in order. The `DataOperations` helper from `Syncfusion.Blazor.Data` handles multiple fields:

```csharp
using Syncfusion.Blazor;       // DataOperations
using Syncfusion.Blazor.Data;  // Sort

if (args.Request.Sort?.Count > 0)
{
    var sorts = args.Request.Sort.Select(s => new Sort { Name = s.Name, Direction = s.Direction }).ToList();
    data = DataOperations.PerformSorting(data, sorts);
}
```

To sort by hand, map `Name` to a property and `Direction == "ascending"` to `OrderBy`/`ThenBy`, otherwise `OrderByDescending`/`ThenByDescending`.

### Filtering

Map each `FilterRequest` to a `WhereFilter` (recursively, because of `Predicates`) and use `DataOperations.PerformFiltering`:

```csharp
private static WhereFilter ToWhereFilter(FilterRequest f) => new()
{
    Field = f.Field,
    Operator = f.Operator,
    value = f.Value,
    IgnoreCase = f.IgnoreCase,
    IgnoreAccent = f.IgnoreAccent,
    IsComplex = f.IsComplex,
    Condition = f.Condition,
    predicates = f.Predicates?.Select(ToWhereFilter).ToList()
};

if (args.Request.Filter?.Count > 0)
{
    data = DataOperations.PerformFiltering(data, args.Request.Filter.Select(ToWhereFilter).ToList(), args.Request.Filter[0].Operator);
}
```

`WhereFilter` uses lowercase `value` and `predicates`. To translate filters to SQL, an API query string or a search engine yourself, walk the tree: a complex node joins its children with `Condition`; a leaf compares `Field` with `Value` using `Operator`.

`Operator` is the lowercase name of a `Syncfusion.Blazor.Operator` value:

| `Operator` | Meaning |
|---|---|
| `equal`, `notequal` | Equal / not equal |
| `greaterthan`, `greaterthanorequal`, `lessthan`, `lessthanorequal` | Comparisons |
| `startswith`, `endswith`, `contains` | Text matching |
| `doesnotstartwith`, `doesnotendwith`, `doesnotcontain` | Negated text matching |
| `isnull`, `isnotnull`, `isempty`, `isnotempty` | Null and empty checks (no `Value`) |
| `like`, `wildcard` | Pattern matching |
| `in`, `notin`, `between`, `notbetween` | Multi-value; sent only by [advanced filtering](advanced-filtering.md). `DataOperations.PerformFiltering` does not evaluate them; expand them first with `MultiValueFilters.Expand` from that page |

Return an error for operators your backend does not support instead of silently ignoring them.

### Searching

```csharp
if (args.Request.Search?.Count > 0)
{
    var searches = args.Request.Search.Select(s => new SearchFilter
    {
        Fields = s.Fields, Key = s.Key, Operator = s.Operator, IgnoreCase = s.IgnoreCase, IgnoreAccent = s.IgnoreAccent
    }).ToList();
    data = DataOperations.PerformSearching(data, searches);
}
```

When translating by hand, a record matches if any field in `Fields` matches `Key` with `Operator`.

### Grouping

Build the group hierarchy from the paged records, one `DataUtil.Group<T>` call per field:

```csharp
IEnumerable result = pageRecords;  // after Skip/Take
if (args.Request.Group?.Count > 0)
{
    var aggregates = args.Request.Aggregates?.Select(a => new Aggregate { Field = a.Field, Type = a.Type }).ToList();
    foreach (var field in args.Request.Group)
    {
        result = DataUtil.Group<OrderData>(result, field, aggregates, 0, null);
    }
}
args.Result = result;
```

Pass the aggregates so each group carries its own aggregate values for group caption and group footer templates. `Count` stays the total number of matching records, not the number of groups.

### Aggregates

```razor
<GridAggregates>
    <GridAggregate>
        <GridAggregateColumns>
            <GridAggregateColumn Field="@nameof(OrderData.Freight)" Type="AggregateType.Sum" Format="N2">
                <FooterTemplate>
                    @{
                        var aggregate = context as AggregateTemplateContext;
                        <span>Sum: @aggregate?.Sum</span>
                    }
                </FooterTemplate>
            </GridAggregateColumn>
        </GridAggregateColumns>
    </GridAggregate>
</GridAggregates>
```

```csharp
// matched = all records after search/filter, before Skip/Take
var aggregates = args.Request.Aggregates?.Select(a => new Aggregate { Field = a.Field, Type = a.Type }).ToList();
if (aggregates?.Count > 0)
{
    args.AggregatesResult = DataUtil.PerformAggregation(matched, aggregates);  // keys like "Freight - sum"
}
```

When the database computes the value, build the key yourself: `args.AggregatesResult = new Dictionary<string, object> { ["Freight - sum"] = total };`.

### Virtual scrolling

Turn on `EnableVirtualization`, give the grid a fixed `Height`, and keep the same handler. The grid sends the block of rows it needs in `Skip` and `Take`.

```razor
@using Syncfusion.Blazor.Grids
@inject OrderService Service

<SfGrid TValue="OrderData" EnableVirtualization="true" Height="400" AllowSorting="true" AllowFiltering="true">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest"></GridEvents>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="150"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        // Skip/Take describe the rows around the viewport, for example Skip = 24, Take = 48.
        var (result, count, _) = Service.GetOrders(args.Request);
        args.Result = result;
        args.Count = count;   // total matching records: sizes the scrollbar
        return Task.CompletedTask;
    }
}
```

Return exactly the requested block, and keep `Count` at the full total of matching records, not the block size.

### Lazy-load grouping

The handler returns captions while `Request.Group` has fields, and records once it does not. The `lazyLoadGroups` argument of `OrderService.GetOrders` in the [complete sample](#complete-sample-all-read-operations) does this:

```csharp
// Inside GetOrders, after counting and aggregating, before paging:
if (lazyLoadGroups && request.Group?.Count > 0)
{
    // Captions for the outermost requested level only; their rows load on expand.
    var captions = DataUtil.Group<OrderData>(matched, request.Group[0], aggregates, 0, null, true, false).Cast<object>().ToList();
    IEnumerable<object> pagedCaptions = captions;
    if (request.Skip > 0) pagedCaptions = pagedCaptions.Skip(request.Skip);
    if (request.Take > 0) pagedCaptions = pagedCaptions.Take(request.Take);
    return (pagedCaptions.ToList(), captions.Count, aggregateResult);
}
```

The fifth argument `true` is `isLazyLoad`: each caption keeps its key, item count and per-group aggregates, but no rows. Because the expand request filters on the caption key, the same method returns the right sub-captions or records without extra code.

```razor
@using Syncfusion.Blazor.Grids
@inject OrderService Service

<SfGrid TValue="OrderData" AllowPaging="true" AllowGrouping="true" AllowSorting="true" AllowFiltering="true">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest"></GridEvents>
    <GridPageSettings PageSize="10"></GridPageSettings>
    <GridGroupSettings Columns="@(new string[] { "ShipCity", "CustomerID" })" EnableLazyLoading="true"></GridGroupSettings>
    <GridAggregates>
        <GridAggregate>
            <GridAggregateColumns>
                <GridAggregateColumn Field="@nameof(OrderData.Freight)" Type="AggregateType.Sum" Format="N2">
                    <GroupCaptionTemplate>
                        @{
                            var aggregate = context as AggregateTemplateContext;
                            <span>Group sum: @aggregate?.Sum</span>
                        }
                    </GroupCaptionTemplate>
                </GridAggregateColumn>
            </GridAggregateColumns>
        </GridAggregate>
    </GridAggregates>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="N2" Width="120"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        var (result, count, aggregates) = Service.GetOrders(args.Request, lazyLoadGroups: true);
        args.Result = result;
        args.Count = count;
        args.AggregatesResult = aggregates;
        return Task.CompletedTask;
    }
}
```

Requests this grid sends with the sample data:

| User action | `Group` | `Filter` | Handler returns |
|---|---|---|---|
| Page opens | `ShipCity, CustomerID` | none | 8 `ShipCity` captions, `Count = 8` |
| Expand `Berlin` | `CustomerID` | `ShipCity equal Berlin` | 1 `CustomerID` caption (`RICSU`) |
| Expand `RICSU` | `null` | `CustomerID equal RICSU` and `ShipCity equal Berlin` | 12 order records |
| Filter `CustomerID` starts with `vi` | `ShipCity, CustomerID` | `CustomerID startswith vi` | 2 captions (`Lyon`, `Reims`) |

With a database, run the filtered query for the requested level and pass the rows to `DataUtil.Group` with `isLazyLoad: true`, as above. The rows stay on the server; only the captions go to the grid. Build captions with `DataUtil.Group` rather than creating `Group<T>` objects by hand, because the grid relies on the values it fills in.

---

## Complete Sample: All Read Operations

A service that handles paging, virtual scrolling, sorting, filtering, searching, grouping, lazy-load grouping and aggregates over an in-memory list, and a grid page that uses it. Register the service with `builder.Services.AddSingleton<OrderService>();` in `Program.cs`.

**OrderService.cs**

```csharp
using System.Collections;
using Syncfusion.Blazor;
using Syncfusion.Blazor.Data;
using Syncfusion.Blazor.Grids;

public class OrderService
{
    public List<OrderData> Orders { get; } = Enumerable.Range(1, 100).Select(i => new OrderData
    {
        OrderID = 10247 + i,
        CustomerID = new[] { "VINET", "TOMSP", "HANAR", "VICTE", "SUPRD", "CHOPS", "RICSU", "WELLI" }[(i - 1) % 8],
        ShipCity = new[] { "Reims", "Münster", "Rio de Janeiro", "Lyon", "Charleroi", "London", "Berlin", "Madrid" }[(i - 1) % 8],
        Freight = Math.Round(2.15 * i, 2),
        OrderDate = new DateTime(2024, 1, 1).AddDays(i)
    }).ToList();

    // Pass lazyLoadGroups: true from grids that set GridGroupSettings EnableLazyLoading="true".
    public (IEnumerable Result, int Count, IDictionary<string, object>? Aggregates) GetOrders(DataRequest request, bool lazyLoadGroups = false)
    {
        IEnumerable<OrderData> data = Orders;

        // 1. Search and filter: decide which records match.
        if (request.Search?.Count > 0)
        {
            data = DataOperations.PerformSearching(data, request.Search.Select(ToSearchFilter).ToList());
        }
        if (request.Filter?.Count > 0)
        {
            data = DataOperations.PerformFiltering(data, request.Filter.Select(ToWhereFilter).ToList(), request.Filter[0].Operator);
        }

        // 2. Sort.
        if (request.Sort?.Count > 0)
        {
            data = DataOperations.PerformSorting(data, request.Sort.Select(s => new Sort { Name = s.Name, Direction = s.Direction }).ToList());
        }

        // 3. Count and aggregate before paging.
        var matched = data.ToList();
        int count = matched.Count;
        List<Aggregate>? aggregates = request.Aggregates?.Select(a => new Aggregate { Field = a.Field, Type = a.Type }).ToList();
        IDictionary<string, object>? aggregateResult = aggregates?.Count > 0 ? DataUtil.PerformAggregation(matched, aggregates) : null;

        // Lazy-load grouping: return captions for the outermost requested level; rows load on expand.
        if (lazyLoadGroups && request.Group?.Count > 0)
        {
            var captions = DataUtil.Group<OrderData>(matched, request.Group[0], aggregates, 0, null, true, false).Cast<object>().ToList();
            IEnumerable<object> pagedCaptions = captions;
            if (request.Skip > 0) pagedCaptions = pagedCaptions.Skip(request.Skip);
            if (request.Take > 0) pagedCaptions = pagedCaptions.Take(request.Take);
            return (pagedCaptions.ToList(), captions.Count, aggregateResult);
        }

        // 4. Page. Take = 0 means "all records" (for example, during export).
        IEnumerable<OrderData> page = matched;
        if (request.Skip > 0) page = page.Skip(request.Skip);
        if (request.Take > 0) page = page.Take(request.Take);

        // 5. Group the page.
        IEnumerable result = page.ToList();
        foreach (var field in request.Group ?? new List<string>())
        {
            result = DataUtil.Group<OrderData>(result, field, aggregates, 0, null);
        }

        return (result, count, aggregateResult);
    }

    private static SearchFilter ToSearchFilter(SearchRequest s) => new()
    {
        Fields = s.Fields, Key = s.Key, Operator = s.Operator, IgnoreCase = s.IgnoreCase, IgnoreAccent = s.IgnoreAccent
    };

    private static WhereFilter ToWhereFilter(FilterRequest f) => new()
    {
        Field = f.Field, Operator = f.Operator, value = f.Value, IgnoreCase = f.IgnoreCase, IgnoreAccent = f.IgnoreAccent,
        IsComplex = f.IsComplex, Condition = f.Condition, predicates = f.Predicates?.Select(ToWhereFilter).ToList()
    };
}
```

**Orders.razor**

```razor
@page "/orders"
@using Syncfusion.Blazor.Grids
@inject OrderService Service

<SfGrid @ref="Grid" TValue="OrderData" AllowPaging="true" AllowSorting="true" AllowFiltering="true" AllowGrouping="true"
        Toolbar="@(new List<string>() { "Search" })">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest"></GridEvents>
    <GridPageSettings PageSize="5"></GridPageSettings>
    <GridAggregates>
        <GridAggregate>
            <GridAggregateColumns>
                <GridAggregateColumn Field="@nameof(OrderData.Freight)" Type="AggregateType.Sum" Format="N2">
                    <FooterTemplate>
                        @{
                            var aggregate = context as AggregateTemplateContext;
                            <span>Sum: @aggregate?.Sum</span>
                        }
                    </FooterTemplate>
                </GridAggregateColumn>
            </GridAggregateColumns>
        </GridAggregate>
    </GridAggregates>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="N2" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.OrderDate)" HeaderText="Order Date" Format="d" Type="ColumnType.Date" Width="130"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private SfGrid<OrderData> Grid = default!;

    private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        var (result, count, aggregates) = Service.GetOrders(args.Request);
        args.Result = result;
        args.Count = count;
        args.AggregatesResult = aggregates;
        return Task.CompletedTask;
    }
}
```

Results with these 100 records: the pager shows 20 pages and the footer shows `Sum: 10,857.50`. Filtering `CustomerID` with `startswith "vi"` gives 26 records in 6 pages. Grouping by `ShipCity` shows the caption `Ship City: Berlin - 5 items` on page 1.

---

## CRUD Operations

In event-driven mode the grid does not save edits anywhere. Handle these events and write to your data store:

| Event | Args | Use |
|---|---|---|
| `RowUpdating` | `RowUpdatingEventArgs<T>` | Raised for both add and edit. `args.Action` is `SaveActionType.Added` or `SaveActionType.Edited`; the record is `args.Data`. |
| `RowDeleting` | `RowDeletingEventArgs<T>` | `args.Datas` (`List<T>`) holds the records to delete. |
| `OnBatchSave` | `BeforeBatchSaveArgs<T>` | Batch mode only; see [Batch Editing](#batch-editing). |

After the handler returns, the grid raises `OnDataLoad` again, so the view reflects the saved data.

```razor
@using Syncfusion.Blazor.Grids
@inject OrderService Service

<SfGrid TValue="OrderData" AllowPaging="true" Toolbar="@(new List<string>() { "Add", "Edit", "Delete", "Update", "Cancel" })">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest" RowUpdating="UpdateHandler" RowDeleting="DeleteHandler"></GridEvents>
    <GridEditSettings AllowAdding="true" AllowEditing="true" AllowDeleting="true" Mode="EditMode.Normal"></GridEditSettings>
    <GridPageSettings PageSize="10"></GridPageSettings>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" ValidationRules="@(new ValidationRules { Required = true, Number = true })" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" ValidationRules="@(new ValidationRules { Required = true })" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="C2" EditType="EditType.NumericEdit" Width="120"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        var (result, count, _) = Service.GetOrders(args.Request);
        args.Result = result;
        args.Count = count;
        return Task.CompletedTask;
    }

    private void UpdateHandler(RowUpdatingEventArgs<OrderData> args)
    {
        if (args.Action == SaveActionType.Edited)
        {
            var record = Service.Orders.FirstOrDefault(o => o.OrderID == args.Data.OrderID);
            if (record != null)
            {
                record.CustomerID = args.Data.CustomerID;
                record.Freight = args.Data.Freight;
            }
        }
        else
        {
            Service.Orders.Insert(0, args.Data);
        }
    }

    private void DeleteHandler(RowDeletingEventArgs<OrderData> args)
    {
        foreach (var item in args.Datas)
        {
            Service.Orders.RemoveAll(o => o.OrderID == item.OrderID);
        }
    }
}
```

With a database, make the handlers `async Task`, call the repository, and await it, so the refresh that follows reads the saved data.

---

## Batch Editing

In `EditMode.Batch`, the grid collects changes and raises `OnBatchSave` once when the user clicks Update. `args.BatchChanges` has `AddedRecords`, `ChangedRecords` and `DeletedRecords`.

```razor
<SfGrid TValue="OrderData" AllowPaging="true" Toolbar="@(new List<string>() { "Add", "Edit", "Delete", "Update", "Cancel" })">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest" OnBatchSave="BatchSaveHandler"></GridEvents>
    <GridEditSettings AllowAdding="true" AllowEditing="true" AllowDeleting="true" Mode="EditMode.Batch"></GridEditSettings>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.Freight)" HeaderText="Freight" Format="C2" Width="120"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    [Inject] public OrderService Service { get; set; } = default!;

    private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        var (result, count, _) = Service.GetOrders(args.Request);
        args.Result = result;
        args.Count = count;
        return Task.CompletedTask;
    }

    private Task BatchSaveHandler(BeforeBatchSaveArgs<OrderData> args)
    {
        var changes = args.BatchChanges;
        if (changes == null)
        {
            return Task.CompletedTask;
        }
        foreach (var record in changes.ChangedRecords)
        {
            var existing = Service.Orders.FirstOrDefault(o => o.OrderID == record.OrderID);
            if (existing != null)
            {
                existing.CustomerID = record.CustomerID;
                existing.Freight = record.Freight;
            }
        }
        foreach (var record in changes.AddedRecords)
        {
            Service.Orders.Insert(0, record);
        }
        foreach (var record in changes.DeletedRecords)
        {
            Service.Orders.RemoveAll(o => o.OrderID == record.OrderID);
        }
        return Task.CompletedTask;
    }
}
```

With a database, save all three lists in one transaction so a failure leaves no partial batch.

---

## Integration Patterns

### Repository with Entity Framework Core

Pass the `IQueryable` through the same steps so the database does the work. `DataOperations` has `IQueryable<T>` overloads that build translatable expression trees. This sample was run against SQLite through EF Core 8; filters, dates, search, sort, paging and grouping all translated.

```csharp
using Microsoft.EntityFrameworkCore;

public class OrdersDbContext : DbContext
{
    public OrdersDbContext(DbContextOptions<OrdersDbContext> options) : base(options) { }
    public DbSet<OrderData> Orders => Set<OrderData>();
    protected override void OnModelCreating(ModelBuilder modelBuilder) => modelBuilder.Entity<OrderData>().HasKey(o => o.OrderID);
}
```

```csharp
using System.Collections;
using Microsoft.EntityFrameworkCore;
using Syncfusion.Blazor;
using Syncfusion.Blazor.Data;
using Syncfusion.Blazor.Grids;

public class OrderRepository
{
    private static readonly HashSet<string> AllowedFields = typeof(OrderData).GetProperties().Select(p => p.Name).ToHashSet();
    private readonly OrdersDbContext _db;

    public OrderRepository(OrdersDbContext db) => _db = db;

    public async Task<(IEnumerable Result, int Count, IDictionary<string, object>? Aggregates)> GetOrdersAsync(DataRequest request)
    {
        EnsureKnownFields(request);
        IQueryable<OrderData> query = _db.Orders.AsNoTracking();

        if (request.Search?.Count > 0)
        {
            query = DataOperations.PerformSearching(query, request.Search.Select(s => new SearchFilter
            {
                Fields = s.Fields, Key = s.Key, Operator = s.Operator, IgnoreCase = s.IgnoreCase, IgnoreAccent = s.IgnoreAccent
            }).ToList());
        }
        if (request.Filter?.Count > 0)
        {
            query = DataOperations.PerformFiltering(query, request.Filter.Select(ToWhereFilter).ToList(), request.Filter[0].Operator);
        }

        int count = await query.CountAsync();

        Dictionary<string, object>? aggregates = null;
        if (request.Aggregates?.Count > 0)
        {
            aggregates = new Dictionary<string, object>();
            foreach (var aggregate in request.Aggregates)
            {
                if (aggregate.Field == nameof(OrderData.Freight) && aggregate.Type == "Sum")
                {
                    aggregates["Freight - sum"] = await query.SumAsync(o => o.Freight);  // computed in SQL
                }
            }
        }

        if (request.Sort?.Count > 0)
        {
            query = DataOperations.PerformSorting(query, request.Sort.Select(s => new Sort { Name = s.Name, Direction = s.Direction }).ToList());
        }
        if (request.Skip > 0) query = query.Skip(request.Skip);
        if (request.Take > 0) query = query.Take(request.Take);

        IEnumerable result = await query.ToListAsync();
        foreach (var field in request.Group ?? new List<string>())
        {
            result = DataUtil.Group<OrderData>(result, field, request.Aggregates?.Select(a => new Aggregate { Field = a.Field, Type = a.Type }).ToList(), 0, null);
        }
        return (result, count, aggregates);
    }

    // Field names come from the browser. Reject anything that is not a model property.
    private static void EnsureKnownFields(DataRequest request)
    {
        var fields = (request.Sort?.Select(s => s.Name) ?? Enumerable.Empty<string?>())
            .Concat(request.Group ?? new List<string>())
            .Concat(request.Search?.SelectMany(s => s.Fields ?? new List<string>()) ?? Enumerable.Empty<string>())
            .Concat(request.Aggregates?.Select(a => a.Field) ?? Enumerable.Empty<string?>())
            .Concat(Flatten(request.Filter).Select(f => f.Field));
        foreach (var field in fields)
        {
            if (field != null && !AllowedFields.Contains(field))
            {
                throw new ArgumentException($"Unknown field '{field}'.");
            }
        }
    }

    private static IEnumerable<FilterRequest> Flatten(List<FilterRequest>? filters) =>
        filters?.SelectMany(f => new[] { f }.Concat(Flatten(f.Predicates))) ?? Enumerable.Empty<FilterRequest>();

    private static WhereFilter ToWhereFilter(FilterRequest f) => new()
    {
        Field = f.Field, Operator = f.Operator, value = f.Value, IgnoreCase = f.IgnoreCase, IgnoreAccent = f.IgnoreAccent,
        IsComplex = f.IsComplex, Condition = f.Condition, predicates = f.Predicates?.Select(ToWhereFilter).ToList()
    };
}
```

Register the context and repository in `Program.cs`:

```csharp
builder.Services.AddDbContext<OrdersDbContext>(options => options.UseSqlServer(builder.Configuration.GetConnectionString("Orders")));
builder.Services.AddScoped<OrderRepository>();
```

In the component, inject the repository and await it. The markup is the same as in [Orders.razor](#complete-sample-all-read-operations); only the handler changes:

```razor
@inject OrderRepository Repository

@code {
    private async Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        var (result, count, aggregates) = await Repository.GetOrdersAsync(args.Request);
        args.Result = result;
        args.Count = count;
        args.AggregatesResult = aggregates;
    }
}
```

In Blazor Server, a scoped `DbContext` lives for the whole circuit and is not thread-safe. Prefer `IDbContextFactory<T>` and create a context per request when several grids or overlapping requests share a circuit.

### REST API (Blazor WebAssembly or a separate backend)

Post `args.Request` as JSON. The server deserializes it into `DataRequest` (reference `Syncfusion.Blazor.Grid` on the server, or define a DTO with the same JSON names), runs the query, and returns a flat page. The client builds groups, because `Group<T>` objects do not survive JSON.

**OrderPage.cs** (shared by client and server)

```csharp
public class OrderPage
{
    public List<OrderData> Items { get; set; } = new();
    public int Count { get; set; }
    public Dictionary<string, double>? Aggregates { get; set; }
}
```

**Client component**

```razor
@using System.Collections
@using System.Net.Http.Json
@using Syncfusion.Blazor.Data
@using Syncfusion.Blazor.Grids
@inject HttpClient Http

<SfGrid TValue="OrderData" AllowPaging="true" AllowSorting="true" AllowFiltering="true" AllowGrouping="true">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest"></GridEvents>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
        <GridColumn Field="@nameof(OrderData.ShipCity)" HeaderText="Ship City" Width="150"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private async Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        var response = await Http.PostAsJsonAsync("api/orders/query", args.Request);
        response.EnsureSuccessStatusCode();
        var page = await response.Content.ReadFromJsonAsync<OrderPage>() ?? new OrderPage();

        IEnumerable result = page.Items;
        foreach (var field in args.Request.Group ?? new List<string>())
        {
            var aggregates = args.Request.Aggregates?.Select(a => new Aggregate { Field = a.Field, Type = a.Type }).ToList();
            result = DataUtil.Group<OrderData>(result, field, aggregates, 0, null);
        }

        args.Result = result;
        args.Count = page.Count;
        args.AggregatesResult = page.Aggregates?.ToDictionary(a => a.Key, a => (object)a.Value);
    }
}
```

**Server controller**

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Syncfusion.Blazor.Grids;

[ApiController]
[Route("api/orders")]
[Authorize]
public class OrdersController : ControllerBase
{
    private readonly OrderService _service;
    public OrdersController(OrderService service) => _service = service;

    [HttpPost("query")]
    public ActionResult<OrderPage> Query([FromBody] DataRequest request)
    {
        request.Group = null;  // the client builds groups from the returned page
        var (result, count, aggregates) = _service.GetOrders(request);
        return new OrderPage
        {
            Items = result.Cast<OrderData>().ToList(),
            Count = count,
            Aggregates = aggregates?.ToDictionary(a => a.Key, a => Convert.ToDouble(a.Value))
        };
    }
}
```

The `Dictionary<string, double>` keeps aggregate values numeric across JSON. Use a different value type if you return `Min`/`Max` on dates.

### Refresh after external changes

```razor
@using Syncfusion.Blazor.Grids
@inject OrderService Service

<button @onclick="ReloadAsync">Reload</button>

<SfGrid @ref="Grid" TValue="OrderData" AllowPaging="true">
    <GridEvents TValue="OrderData" OnDataLoad="HandleDataRequest"></GridEvents>
    <GridColumns>
        <GridColumn Field="@nameof(OrderData.OrderID)" HeaderText="Order ID" IsPrimaryKey="true" Width="120"></GridColumn>
        <GridColumn Field="@nameof(OrderData.CustomerID)" HeaderText="Customer ID" Width="150"></GridColumn>
    </GridColumns>
</SfGrid>

@code {
    private SfGrid<OrderData> Grid = default!;

    private Task HandleDataRequest(GridLoadEventArgs<OrderData> args)
    {
        var (result, count, _) = Service.GetOrders(args.Request);
        args.Result = result;
        args.Count = count;
        return Task.CompletedTask;
    }

    // Raises OnDataLoad again with the current page, sort, filter and search.
    private async Task ReloadAsync() => await Grid.Refresh();
}
```

---

## Troubleshooting

| Issue | Likely cause | Resolution |
|---|---|---|
| Grid shows no data | No handler on `OnDataLoad` | Add `<GridEvents TValue="T" OnDataLoad="Handler">` inside `<SfGrid>`. |
| Grid shows no data | `args.Result` not set, or set to empty | Assign the records to `args.Result`. |
| Excel or CheckBox filter list is empty | `Result` holds DTOs or anonymous objects | Return `TValue` instances, even when `Request.Select` is set. |
| Grid ignores `DataSource` or `<SfDataManager>` | `OnDataLoad` takes precedence | Use one binding method per grid. |
| Pager disabled or wrong page count | `args.Count` is the page size or `0` | Set `Count` to the total matching records before `Skip`/`Take`. |
| Export or a full-data request returns no rows | Handler calls `.Take(0)` | Apply `Take` only when `Request.Take > 0`. |
| Filtered or searched results incomplete | Filter or search not applied before paging | Apply `Request.Filter` and `Request.Search` first, then count, then page. |
| Only the first filter condition works | Handler reads `Filter[0]` as a leaf | The top item is a complex node; walk `Predicates` recursively. |
| Only the first sort column works | Handler applies `Sort.FirstOrDefault()` | Apply all `SortRequest` items in order. |
| Footer aggregate shows `0` | `AggregatesResult` not set, or wrong key | Use keys like `"Freight - sum"` (field, space, hyphen, space, lowercase type). |
| Aggregates change per page | Aggregates computed after `Skip`/`Take` | Compute them on all matching records. |
| Grouped data appears ungrouped | `Result` holds flat records | Build `Group<T>` objects with `DataUtil.Group<T>` for each field in `Request.Group`. |
| Duplicate groups, or a group split across pages in the wrong order | Groups built in the wrong order, or records not sorted before paging | Group in `Request.Group` order so each record has one group path, and apply `Request.Sort` (it includes the group fields) before `Skip`/`Take`. |
| Lazy-load grid shows expanded groups with rows on first load | Handler returns full groups for the caption request | Build captions with `DataUtil.Group<T>(..., isLazyLoad: true)` for `Request.Group[0]` only (pass `lazyLoadGroups: true` in the sample service). |
| Expanding a lazy-load caption shows no rows | Handler ignores the expand request's `Filter`, or returns captions when `Request.Group` is `null` | Apply `Request.Filter` and return the flat records when `Request.Group` is `null`. |
| Lazy-load pager counts groups, not records | `Count` is the number of captions | Expected: the grid pages through the visible captions plus the rows of expanded groups (8 captions, then 21 rows after expanding one group of 12 in the sample). |
| Virtual scrollbar too short, or scrolling stops early | `Count` is the block size | Set `Count` to the total matching records. |
| Edits vanish after save | Save handler does not persist | Write to the store in `RowUpdating`, `RowDeleting` or `OnBatchSave`; the grid reloads from your handler. |
| New row missing after add | Added record does not match the current filter or page | Expected: the grid shows what the next `OnDataLoad` returns. |
| `InvalidOperationException` from `DbContext` | Overlapping requests share one context | Use `IDbContextFactory<T>` and a context per request. |

---

## Limitations and Best Practices

### Limitations

- The grid does no data processing in this mode. Every operation you enable (`AllowPaging`, `AllowSorting`, `AllowFiltering`, `AllowGrouping`, search toolbar, aggregates) must be handled in your code, or it has no effect.
- The grid does not persist edits. Without `RowUpdating`, `RowDeleting` or `OnBatchSave` handlers, saved edits are lost on the next request.
- With standard (not lazy) grouping, captions count the records in the returned page, because grouping runs after paging. Lazy-load grouping counts every record in the group.
- `DataRequest` has no lazy-load flag. The handler must know from the grid's own settings whether to return lazy captions.
- Infinite scrolling is not described for `OnDataLoad`; verify it before you depend on it.
- `FilterRequest.ColumnType` is internal. Infer a value's type from your model, not from the request.

### Best practices

- Keep the handler thin. Put query logic in an injected service or repository so it can be tested and reused by an API.
- Follow the order search, filter, sort, count and aggregate, page, group.
- Guard `Skip` and `Take` with `> 0`.
- Validate every field name in `Sort`, `Filter`, `Search`, `Group` and `Aggregates` against your model before building a query. The values come from the browser, and a crafted request can name any property.
- Enforce authorization and tenant filters in the service, not in the grid. A user can change the request but not your server code.
- Do not trust `Take` as a safe limit on a public API. Cap it at the largest page or block you allow. `Take = 0` (all matching records) is legitimate for export and for lazy-load caption and expand requests, so decide per caller whether to allow it.
- Use `async` handlers and `await` all I/O. Do not block with `.Result` or `.Wait()`.
- Call `await Grid.Refresh()` when data changes outside the grid.
- Use one binding method per grid: `OnDataLoad`, `DataSource`, or `<SfDataManager>`.
