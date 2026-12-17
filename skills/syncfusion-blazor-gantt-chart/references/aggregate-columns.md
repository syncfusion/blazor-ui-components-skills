# Aggregate Columns

## Table of Contents
- [When to Read](#when-to-read)
- [Overview](#overview)
- [Component Structure](#component-structure)
- [GanttAggregateColumn Attributes](#ganttaggregatecolumn-attributes)
- [Aggregate Types](#aggregate-types)
- [Reading the Result in FooterTemplate](#reading-the-result-in-footertemplate)
- [Complete Example](#complete-example)
- [Demo and API Links](#demo-and-api-links)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## When to Read

Use this reference when you need to:
- Show footer summaries or totals for task fields
- Configure `GanttAggregates` with a type, format and footer template

---

## Overview

Aggregate columns calculate summary values for task fields and display them in the Gantt Chart's footer row. They are configured through the `Aggregates` property, using child components.

---

## Component Structure

`GanttAggregates` > `GanttAggregate` > `GanttAggregateColumns` > `GanttAggregateColumn`

---

## GanttAggregateColumn Attributes

| Attribute | Meaning |
|---|---|
| `Field` | Task field to summarise |
| `ColumnName` | Column under which the result shows, when different from `Field` |
| `Type` | A `GanttAggregateType` value |
| `Format` | Number format, for example `N0`, `N`, `C2` |
| `FooterTemplate` | Template whose `context` is cast to `AggregateTemplateContext` |

---

## Aggregate Types

| `GanttAggregateType` | Meaning |
|---|---|
| Sum | Total of the field values |
| Average | Mean of the field values |
| Count | Number of values |
| Min | Smallest value |
| Max | Largest value |
| TrueCount | Number of true values in a boolean field |
| FalseCount | Number of false values in a boolean field |
| Custom | User-defined calculation; no further detail in the request |

For `Custom`: Refer to the official Syncfusion Gantt aggregate documentation for the custom aggregate function.

---

## Reading the Result in FooterTemplate

Cast `context` to `Syncfusion.Blazor.Grids.AggregateTemplateContext` and read the value, for example `.Sum` or `.Average`.

---

## Complete Example

```razor
@using Syncfusion.Blazor.Gantt
<SfGantt DataSource="@TaskCollection">
    <GanttColumns>
        <GanttColumn Field="TotalQuantity" HeaderText="Total Quantity" />
        <GanttColumn Field="Sales" HeaderText="Sales" />
        <GanttColumn Field="UnitPrice" HeaderText="Unit Price" />
    </GanttColumns>
    <GanttAggregates>
        <GanttAggregate>
            <GanttAggregateColumns>
                <GanttAggregateColumn Field="Units"
                                    ColumnName="TotalQuantity"
                                    Type="GanttAggregateType.Sum"
                                    Format="N0">
                    <FooterTemplate>
                        @($"Total Qty: {(context as Syncfusion.Blazor.Grids.AggregateTemplateContext)!.Sum}")
                    </FooterTemplate>
                </GanttAggregateColumn>
                <GanttAggregateColumn Field="Sales"
                                    Type="GanttAggregateType.Sum"
                                    Format="N">
                    <FooterTemplate>
                        @($"Total Sales: {(context as Syncfusion.Blazor.Grids.AggregateTemplateContext)!.Sum}")
                    </FooterTemplate>
                </GanttAggregateColumn>
                <GanttAggregateColumn Field="UnitPrice"
                                    Type="GanttAggregateType.Average"
                                    Format="C2">
                    <FooterTemplate>
                        @($"Avg Unit Price: {(context as Syncfusion.Blazor.Grids.AggregateTemplateContext)!.Average}")
                    </FooterTemplate>
                </GanttAggregateColumn>
            </GanttAggregateColumns>
        </GanttAggregate>
    </GanttAggregates>
</SfGantt>
```

---

## Demo and API Links

- Demo: https://sfblazor.azurewebsites.net/release/net11/demos/gantt-chart/default-aggregate?theme=fluent2
- API (`Aggregates` property): https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Gantt.SfGantt-1.html#properties

---

## Best Practices

- Use `ColumnName` when the summary should appear under a different column than the summarised field.
- Pick `Format` to match the type of the result (`N0`, `N`, `C2`).
- Cast `context` to `AggregateTemplateContext` inside every `FooterTemplate`.

---

## Troubleshooting

- **Footer shows nothing for an aggregate**: the `GanttAggregateColumn` has no matching `Field` or `ColumnName` column. Check that it names a mapped field or an existing column.
- **Result appears under the wrong column**: set `ColumnName` to the target column.
