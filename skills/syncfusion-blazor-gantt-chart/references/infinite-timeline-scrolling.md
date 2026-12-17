# Infinite Timeline Scrolling

## Table of Contents
- [When to Read](#when-to-read)
- [Overview](#overview)
- [Forward Extension](#forward-extension)
- [Backward Extension](#backward-extension)
- [Project Dates Are Not Modified](#project-dates-are-not-modified)
- [Complete Example](#complete-example)
- [Demo and API Links](#demo-and-api-links)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## When to Read

Use this reference when you need to:
- Let users scroll the Gantt timeline endlessly
- Enable `EnableInfiniteTimelineScroll` on `SfGantt`
- Understand how the timeline extends forward and backward

---

## Overview

`EnableInfiniteTimelineScroll` is a boolean property on `SfGantt`. When it is `true`, the visible timeline extends as the user navigates. For timeline tiers and units, see [timeline-configuration.md](timeline-configuration.md).

---

## Forward Extension

With the property enabled, the timeline extends forward when navigation reaches the end of the current view using the horizontal scrollbar or the forward scroll arrow.

---

## Backward Extension

The timeline extends backward only when the backward scroll arrow is used. Scrolling back with the horizontal scrollbar does not extend it.

---

## Project Dates Are Not Modified

Only the visible timeline range changes. The underlying project dates are not modified.

---

## Complete Example

```razor
@using Syncfusion.Blazor.Gantt
<SfGantt DataSource="@TaskCollection"
         EnableInfiniteTimelineScroll="true">
    <GanttTimelineSettings TimelineUnitSize="60">
        <GanttTopTierSettings Unit="TimelineViewMode.Year" />
        <GanttBottomTierSettings Unit="TimelineViewMode.Month" />
    </GanttTimelineSettings>
</SfGantt>
```

---

## Demo and API Links

- Demo: https://sfblazor.azurewebsites.net/release/net11/demos/gantt-chart/infinite-timeline-scrolling?theme=fluent2
- API: https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Gantt.SfGantt-1.html#Syncfusion_Blazor_Gantt_SfGantt_1_EnableInfiniteTimelineScroll

---

## Best Practices

- Set `EnableInfiniteTimelineScroll="true"` on `SfGantt`, not on the timeline settings.
- Tell users that moving backward needs the backward scroll arrow.
- Do not rely on it to change project dates; it changes the visible range only.

---

## Troubleshooting

- **Timeline stays fixed to the current range**: `EnableInfiniteTimelineScroll` is false or unset. Set it to `true`.
- **Timeline does not extend backward when dragging the scrollbar**: backward extension happens only with the backward scroll arrow.
- **Project start or end date did not change**: expected; only the visible timeline range is extended.
