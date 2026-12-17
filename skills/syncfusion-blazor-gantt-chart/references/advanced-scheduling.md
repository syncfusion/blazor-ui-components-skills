# Advanced Scheduling

## Table of Contents
- [When to Read](#when-to-read)
- [Overview](#overview)
- [Properties](#properties)
- [DaysPerWeek and WorkWeek](#daysperweek-and-workweek)
- [Complete Example](#complete-example)
- [Demo and API Links](#demo-and-api-links)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## When to Read

Use this reference when you need to:
- Customize duration and work unit conversions
- Set `HoursPerDay`, `DaysPerWeek` or `DaysPerMonth`

---

## Overview

These `SfGantt` properties customize duration and work conversions to match scheduling conventions.

---

## Properties

| Property | Type | Meaning |
|---|---|---|
| `HoursPerDay` | double | Hours in a working day |
| `DaysPerWeek` | int | Day count used for week-based conversions |
| `DaysPerMonth` | int | Day count used for month-based conversions |

---

## DaysPerWeek and WorkWeek

`DaysPerWeek` affects conversions only. The working days are configured separately with `WorkWeek`; see [working-time-holidays-timezone.md](working-time-holidays-timezone.md).

---

## Complete Example

```razor
@using Syncfusion.Blazor.Gantt
<SfGantt DataSource="@TaskCollection"
        HoursPerDay="@hoursPerDay"
        DaysPerWeek="@daysPerWeek"
        DaysPerMonth="@daysPerMonth">
</SfGantt>
@code {
    public double hoursPerDay { get; set; } = 8;
    public int daysPerWeek { get; set; } = 5;
    public int daysPerMonth { get; set; } = 20;
}
```

---

## Demo and API Links

- Demo: https://sfblazor.azurewebsites.net/release/net11/demos/gantt-chart/advanced-scheduling?theme=fluent2
- API (`HoursPerDay`, `DaysPerWeek`, `DaysPerMonth`): https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Gantt.SfGantt-1.html#properties

---

## Best Practices

- Bind the values from `@code` fields so they can change at run time.
- Use `WorkWeek` to choose working days and these properties to set conversion counts.
- Use `double` for `HoursPerDay` and `int` for the other two.

---

## Troubleshooting

- **Changing `DaysPerWeek` does not change which days are working**: it affects conversions only. Configure working days with `WorkWeek`.
