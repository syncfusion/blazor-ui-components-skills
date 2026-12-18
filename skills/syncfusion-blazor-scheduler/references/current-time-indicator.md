# Current Time Indicator

## Table of Contents
- [Overview](#overview)
- [Show or Hide the Indicator](#show-or-hide-the-indicator)
- [Configure the Indicator](#configure-the-indicator)
- [Settings Reference](#settings-reference)
- [Supported Views](#supported-views)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)
- [Format Notes](#format-notes)

## Overview

The current time indicator is a line that marks the current time in the schedule.
`ShowTimeIndicator` on `SfSchedule` turns the indicator on or off. The
`ScheduleCurrentTimeIndicatorSettings` child component changes how the indicator looks
and where it appears. Use it only when the default indicator does not fit your layout.

## Show or Hide the Indicator

`ShowTimeIndicator` defaults to `true`. Set it to `false` to remove the indicator from the
schedule entirely:

```cshtml
@using Syncfusion.Blazor.Schedule

<SfSchedule TValue="AppointmentData" Height="600px" ShowTimeIndicator="false" @bind-SelectedDate="@SelectedDate">
    <ScheduleViews>
        <ScheduleView Option="View.Week"></ScheduleView>
    </ScheduleViews>
    <ScheduleEventSettings DataSource="@DataSource"></ScheduleEventSettings>
</SfSchedule>

@code {
    public DateTime SelectedDate = DateTime.Now;
    List<AppointmentData> DataSource = new List<AppointmentData>();

    public class AppointmentData
    {
        public int Id { get; set; }
        public string Subject { get; set; }
        public DateTime StartTime { get; set; }
        public DateTime EndTime { get; set; }
    }
}
```

## Configure the Indicator

Add `ScheduleCurrentTimeIndicatorSettings` inside `SfSchedule`. The settings apply only when
`ShowTimeIndicator` is `true`:

```cshtml
@using Syncfusion.Blazor.Schedule

<SfSchedule TValue="AppointmentData" Height="600px" @bind-SelectedDate="@SelectedDate">
    <ScheduleCurrentTimeIndicatorSettings ShowTime="false" ShowPreviousDates="false" OnTop="false"></ScheduleCurrentTimeIndicatorSettings>
    <ScheduleViews>
        <ScheduleView Option="View.Week"></ScheduleView>
    </ScheduleViews>
    <ScheduleEventSettings DataSource="@DataSource"></ScheduleEventSettings>
</SfSchedule>

@code {
    public DateTime SelectedDate = DateTime.Now;
    List<AppointmentData> DataSource = new List<AppointmentData>
    {
        new AppointmentData { Id = 1, Subject = "Explosion of Betelgeuse Star", StartTime = new DateTime(DateTime.Now.Year, DateTime.Now.Month, DateTime.Now.Day, 14, 30, 0), EndTime = new DateTime(DateTime.Now.Year, DateTime.Now.Month, DateTime.Now.Day, 16, 0, 0) }
    };

    public class AppointmentData
    {
        public int Id { get; set; }
        public string Subject { get; set; }
        public DateTime StartTime { get; set; }
        public DateTime EndTime { get; set; }
    }
}
```

Bind the settings to fields to change them at run time. The schedule updates when a value changes.

## Settings Reference

| Property | Default | Effect |
|----------|---------|--------|
| `ShowTime` | `true` | Shows the time label on the indicator. When `false`, only the time label is hidden. The line still renders. |
| `ShowPreviousDates` | `true` | Draws the line across previous dates in the view. When `false`, the line stays in the current date column. Applies only to the Day, Week and WorkWeek views. |
| `OnTop` | `true` | Draws the line above appointments. When `false`, the line sits behind them. |

## Supported Views

The settings apply to these views:

- Day, Week and WorkWeek
- TimelineDay, TimelineWeek and TimelineWorkWeek

`ShowPreviousDates` has no effect in the timeline views. The timeline views never draw the
indicator on previous dates.

## Best Practices

- Keep `ShowTimeIndicator` at its default of `true`, and use the settings component only to adjust the indicator. The settings have no effect while the indicator is off.
- Bind the settings to fields, such as `ShowTime="@showTime"`. The component pushes each change to the schedule, so the indicator updates without a reload.
- Set `ShowTime="false"` when the time label clutters a dense header, and keep the line. The line still shows the current time for the user.
- Set `OnTop="false"` only when the line must sit behind appointments. Check that appointments stay readable with the line behind them.
- Set `ShowPreviousDates="false"` in Week or WorkWeek views when users should see the line only on today's column.
- Test the layout with a long schedule. Previous-date lines and overlapping appointments change the most when the view is wide.

## Common Mistakes

- Placing `ScheduleCurrentTimeIndicatorSettings` outside `SfSchedule`. The component must sit inside the scheduler tag.
- Setting the settings and expecting a line while `ShowTimeIndicator` is `false`. No line appears.
- Expecting `ShowPreviousDates="false"` to limit the line in a timeline view. Timeline views never draw the indicator on previous dates, so the setting changes nothing there.
- Setting `OnTop="false"` without checking the view. Appointments drawn over the line can hide it, so check the view with real data.

## Format Notes

- Place `ScheduleCurrentTimeIndicatorSettings` directly inside `SfSchedule`, next to the
  other child settings components such as `ScheduleWorkHours` and `ScheduleTimeScale`.
- The three properties are Boolean values. Write them as `"true"` or `"false"`, or bind them
  to `bool` fields.
- `ShowTimeIndicator` belongs to `SfSchedule`. The settings component does not turn the
  indicator on.
