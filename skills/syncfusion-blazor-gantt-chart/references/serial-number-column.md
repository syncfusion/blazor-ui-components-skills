# Serial Number Column

## Table of Contents
- [When to Read](#when-to-read)
- [Overview](#overview)
- [When Numbers Update](#when-numbers-update)
- [Complete Example](#complete-example)
- [Demo Link](#demo-link)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## When to Read

Use this reference when you need to:
- Show automatic row numbers (an S.No column)
- Use `EnableSerialNumber` with a `SerialNumber` column

---

## Overview

Set `EnableSerialNumber="true"` on `SfGantt` and add a `GanttColumn` with `Field="SerialNumber"`. The Gantt Chart shows sequential row numbers based on the current visible task order. No serial number field is needed in the data source. For general column options, see [column-basics-and-formatting.md](column-basics-and-formatting.md).

---

## When Numbers Update

The numbers are updated automatically when:
1. Tasks are expanded or collapsed
2. Tasks are added or deleted
3. Rows are reordered through row drag-and-drop
4. The Gantt is refreshed

---

## Complete Example

```razor
@using Syncfusion.Blazor.Gantt
<SfGantt DataSource="@TaskCollection"
         EnableSerialNumber="true">
    <GanttColumns>
        <GanttColumn Field="SerialNumber" HeaderText="S.No" Width="80"></GanttColumn>
        <GanttColumn Field="TaskId" HeaderText="Task ID" Width="100"></GanttColumn>
        <GanttColumn Field="TaskName" HeaderText="Task Name" Width="200"></GanttColumn>
        <GanttColumn Field="StartDate" HeaderText="Start Date"></GanttColumn>
    </GanttColumns>
</SfGantt>
```

---

## Demo Link

https://sfblazor.azurewebsites.net/release/net11/demos/gantt-chart/serial-number-column?theme=fluent2

---

## Best Practices

- Do not add a serial number property to the task model; the Gantt generates the numbers.
- Use `Field="SerialNumber"` exactly for the column.

---

## Troubleshooting

- **The S.No column is empty or missing numbers**: the `SerialNumber` column is defined but `EnableSerialNumber` is not true. Set `EnableSerialNumber="true"` on `SfGantt`.
- **Numbers differ from task IDs**: expected; numbers follow the current visible task order.
