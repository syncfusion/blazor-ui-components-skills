# Markers and Labels

## Table of Contents
- [When to Read](#when-to-read)
- [Event Markers](#event-markers)
- [Event Marker Properties](#event-marker-properties)
- [Multiple Event Markers on the Same Date](#multiple-event-markers-on-the-same-date)
- [Label Configuration](#label-configuration)
- [Label Templates](#label-templates)
- [Data Markers](#data-markers)
- [Complete Example](#complete-example)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## When to Read

Use this reference when you need to:
- Add vertical event markers (deadlines, milestones, sprints) to the timeline
- Display left, right, and bottom labels on taskbars
- Render custom HTML/components inside taskbar labels
- Mark individual tasks with data markers

---

## Event Markers

Event markers are vertical lines drawn across the chart panel at specific dates. Use them to highlight dates like project deadlines, sprint boundaries, or holidays.

```razor
@using Syncfusion.Blazor.Gantt

<SfGantt DataSource="@TaskCollection" Height="450px" Width="900px">
    <GanttTaskFields Id="TaskID" Name="TaskName" StartDate="StartDate"
                     Duration="Duration" ParentID="ParentID" />
    <GanttEventMarkers>
        <GanttEventMarker Day="@(new DateTime(2024, 04, 10))"
                          Label="Sprint 1 End"
                          CssClass="sprint-marker" />
        <GanttEventMarker Day="@(new DateTime(2024, 04, 25))"
                          Label="Project Deadline"
                          CssClass="deadline-marker" />
        <GanttEventMarker Day="@DateTime.Today"
                          Label="Today" />
    </GanttEventMarkers>
</SfGantt>

<style>
    .sprint-marker   .e-gantt-event-marker { border-left: 2px dashed #4e73df; }
    .deadline-marker .e-gantt-event-marker { border-left: 2px solid #e74a3b; }
</style>
```

---

## Event Marker Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `Day` | `DateTime` | ✅ | The date where the marker line is drawn |
| `Label` | `string` | | Text label shown next to the marker line |
| `CssClass` | `string` | | CSS class applied to the marker element for custom styling |
| `Top` | `string` | | Vertical alignment for the marker label. Used to prevent label overlap when multiple event markers are rendered on the same date |

---

## Multiple Event Markers on the Same Date

The `Top` property enables vertical alignment customization for event marker labels. This property helps prevent label overlap when multiple event markers are rendered on the same date, improving clarity and readability.

The component supports multiple event markers simultaneously, allowing comprehensive tracking of various project-critical dates within the same timeline view. Each marker maintains independent configuration while sharing the common timeline space.

The following implementation demonstrates event marker integration within a Blazor Gantt Chart, showcasing timeline-wide event highlighting:

```razor
@using Syncfusion.Blazor.Gantt

<SfGantt @ref="GanttInstance" DataSource="@TaskCollection" Height="450px" Width="100%" ProjectStartDate="@(new DateTime(2026, 3, 27))" ProjectEndDate="@(new DateTime(2026, 7, 6))" TreeColumnIndex="1" ScrollToTaskbarOnClick="true">
	<GanttTaskFields Id="TaskId" Name="TaskName" StartDate="StartDate" EndDate="EndDate" Duration="Duration" Progress="Progress" ParentID="ParentId" Dependency="Predecessor">
	</GanttTaskFields>
	<GanttColumns>
		<GanttColumn Field="TaskId" HeaderText="Task Id"></GanttColumn>
		<GanttColumn Field="TaskName" HeaderText="Task Name" ClipMode="Syncfusion.Blazor.Grids.ClipMode.EllipsisWithTooltip"></GanttColumn>
		<GanttColumn Field="StartDate" HeaderText="Start Date"></GanttColumn>
		<GanttColumn Field="EndDate" HeaderText="End Date"></GanttColumn>
		<GanttColumn Field="Duration" HeaderText="Duration"></GanttColumn>
		<GanttColumn Field="Predecessor" HeaderText="Dependency"></GanttColumn>
		<GanttColumn Field="Progress" HeaderText="Progress"></GanttColumn>
	</GanttColumns>
	<GanttEventMarkers>
		<GanttEventMarker Day="@ResearchPhaseDate" Label="Research phase" CssClass="e-custom-event-marker"></GanttEventMarker>
		<GanttEventMarker Day="@ResearchPhaseDate" Label="Demand Analysis" CssClass="e-custom-event-marker" Top="150px"></GanttEventMarker>
		<GanttEventMarker Day="@DesignPhaseDate" Label="Design phase" CssClass="e-custom-event-marker" Top="150px"></GanttEventMarker>
		<GanttEventMarker Day="@DesignPhaseDate" Label="Competitor Analysis" CssClass="e-custom-event-marker" Top="300px"></GanttEventMarker>
	</GanttEventMarkers>
	<GanttSplitterSettings Position="28%"></GanttSplitterSettings>
	<GanttLabelSettings LeftLabel="TaskName" TValue="TaskData"></GanttLabelSettings>
</SfGantt>

@code{
	internal SfGantt<TaskData>? GanttInstance { get; set; }
	internal List<TaskData> TaskCollection { get; set; } = new List<TaskData>();
	public DateTime ResearchPhaseDate { get; set; } = new DateTime(2026, 04, 09);
	public DateTime DesignPhaseDate { get; set; } = new DateTime(2026, 04, 30);

	protected override async Task OnInitializedAsync()
	{
		TaskCollection = GetTaskCollection();
		await Task.CompletedTask.ConfigureAwait(true);
	}
    internal sealed class TaskData
    {
        public int TaskId { get; set; }
        public string TaskName { get; set; } = string.Empty;
        public DateTime StartDate { get; set; }
        public DateTime EndDate { get; set; }
        public string? Duration { get; set; }
        public int Progress { get; set; }
        public int? ParentId { get; set; }
        public string Predecessor { get; set; } = string.Empty;
    }
    internal static List<TaskData> GetTaskCollection()
    {
        List<TaskData> Tasks = new List<TaskData>() {
                new TaskData() { TaskId = 1, TaskName = "Product concept ", StartDate = new DateTime(2026, 04, 02), EndDate = new DateTime(2026, 04, 08), Duration = "5 days" },
                new TaskData() { TaskId = 2, TaskName = "Defining the product usage", StartDate = new DateTime(2026, 04, 02), EndDate = new DateTime(2026, 04, 08), Duration = "3", Progress = 30, ParentId = 1 },
                new TaskData() { TaskId = 3, TaskName = "Defining the target audience", StartDate = new DateTime(2026, 04, 02), EndDate = new DateTime(2026, 04, 04), Duration = "3", Progress = 40, ParentId = 1 },
                new TaskData() { TaskId = 4, TaskName = "Prepare product sketch and notes", StartDate = new DateTime(2026, 04, 05), EndDate = new DateTime(2026, 04, 08), Duration = "2", Progress = 30, ParentId = 1, Predecessor = "2" },
                new TaskData() { TaskId = 5, TaskName = "Concept approval", StartDate = new DateTime(2026, 04, 08), EndDate = new DateTime(2026, 04, 08), Duration = "0", Predecessor = "3,4" },
                new TaskData() { TaskId = 6, TaskName = "Market research", StartDate = new DateTime(2026, 04, 09), EndDate = new DateTime(2026, 04, 18), Duration = "4", Progress = 30 },
                new TaskData() { TaskId = 7, TaskName = "Demand analysis", StartDate = new DateTime(2026, 04, 09), EndDate = new DateTime(2026, 04, 12), Duration = "4", Progress = 40, ParentId = 6 },
                new TaskData() { TaskId = 8, TaskName = "Customer strength", StartDate = new DateTime(2026, 04, 09), EndDate = new DateTime(2026, 04, 12), Duration = "4", Progress = 30, ParentId = 7, Predecessor = "5" },
                new TaskData() { TaskId = 9, TaskName = "Market opportunity analysis", StartDate = new DateTime(2026, 04, 09), EndDate = new DateTime(2026, 04, 12), Duration = "4", ParentId = 7, Predecessor = "5" },
                new TaskData() { TaskId = 10, TaskName = "Competitor analysis", StartDate = new DateTime(2026, 04, 15), EndDate = new DateTime(2026, 04, 18), Duration = "4", Progress = 30, ParentId = 6, Predecessor = "7,8" },
                new TaskData() { TaskId = 11, TaskName = "Product strength analysis", StartDate = new DateTime(2026, 04, 15), EndDate = new DateTime(2026, 04, 18), Duration = "4", Progress = 40, ParentId = 6, Predecessor = "9" },
                new TaskData() { TaskId = 12, TaskName = "Research completed", StartDate = new DateTime(2026, 04, 22), EndDate = new DateTime(2026, 04, 22), Duration = "0", Progress = 30, ParentId = 6, Predecessor = "10"},
                new TaskData() { TaskId = 13, TaskName = "Product design and development", StartDate = new DateTime(2026, 04, 19), EndDate = new DateTime(2026, 05, 16), Duration = "20" },
                new TaskData() { TaskId = 14, TaskName = "Functionality design", StartDate = new DateTime(2026, 04, 19), EndDate = new DateTime(2026, 04, 23), Duration = "3", Progress = 30, ParentId = 13, Predecessor = "12" },
                new TaskData() { TaskId = 15, TaskName = "Quality design", StartDate = new DateTime(2026, 04, 19), EndDate = new DateTime(2026, 04, 23), Duration = "3", Progress = 40, ParentId = 13, Predecessor = "12" },
                new TaskData() { TaskId = 16, TaskName = "Define reliability", StartDate = new DateTime(2026, 04, 24), EndDate = new DateTime(2026, 04, 25), Duration = "2", Progress = 30, ParentId = 13, Predecessor = "15" },
                new TaskData() { TaskId = 17, TaskName = "Identifying raw materials", StartDate = new DateTime(2026, 04, 24), EndDate = new DateTime(2026, 04, 25), Duration = "2", ParentId = 13, Predecessor = "15" },
                new TaskData() { TaskId = 18, TaskName = "Define cost plan", StartDate = new DateTime(2026, 04, 26), EndDate = new DateTime(2026, 04, 29), Duration = "2", Progress = 30, ParentId = 13, Predecessor = "17" },
                new TaskData() { TaskId = 19, TaskName = "Define manufacturing cost", StartDate = new DateTime(2026, 04, 26), EndDate = new DateTime(2026, 04, 29), Duration = "2", Progress = 40, ParentId = 18, Predecessor = "17" },
                new TaskData() { TaskId = 20, TaskName = "Define selling cost", StartDate = new DateTime(2026, 04, 26), EndDate = new DateTime(2026, 04, 29), Duration = "2", Progress = 30, ParentId = 18, Predecessor = "17" },
            };
        return Tasks;
    }
}

<style>
.e-gantt .e-gantt-chart .e-custom-event-marker {
    width: 1px;
    border-left: 2px red dotted;
}
</style>
```

> Multiple event markers may overlap when they are configured without the `Top` property or when the same value is assigned to multiple markers, as they are rendered at the same vertical position.



---

## Label Configuration

Gantt supports three label positions relative to each taskbar: left, right, and bottom.

```razor
<SfGantt DataSource="@TaskCollection" Height="450px" Width="900px">
    <GanttTaskFields Id="TaskID" Name="TaskName" StartDate="StartDate"
                     Duration="Duration" Progress="Progress" ParentID="ParentID" />
    <GanttLabelSettings LeftLabel="TaskID"
                        RightLabel="Progress"
                        TValue="TaskData" />
</SfGantt>
```

**Label binding accepts:**
- A **field name string** from the data model (e.g. `"TaskName"`, `"Progress"`)
- A **template** (see Label Templates below)

### Label Positions

| Position | Property | Renders |
|----------|----------|---------|
| Left | `LeftLabel` | To the left of the taskbar |
| Right | `RightLabel` | To the right of the taskbar |
| Bottom | `BottomLabel` | Below the taskbar |

---

## Label Templates

Use `RenderFragment` templates inside `GanttLabelSettings` for custom label content:

```razor
<GanttLabelSettings TValue="TaskData">
    <LeftLabelTemplate>
        @{
            var task = context as TaskData;
        }
        <div style="font-size:11px; color:#555; white-space:nowrap;">
            #@task.TaskID
        </div>
    </LeftLabelTemplate>

    <RightLabelTemplate>
        @{
            var task = context as TaskData;
        }
        <div style="font-size:11px; color:#4e73df; white-space:nowrap;">
            @task.Progress%
        </div>
    </RightLabelTemplate>

    <BottomLabelTemplate>
        @{
            var task = context as TaskData;
        }
        @if (!string.IsNullOrEmpty(task.AssignedTo))
        {
            <div style="font-size:10px; color:#999;">@task.AssignedTo</div>
        }
    </BottomLabelTemplate>
</GanttLabelSettings>
```

> **Note:** Templates and string binding are mutually exclusive per position. If you use a template, do not set the string property for the same position.

---

## Data Markers

Data markers are note indicators displayed on individual task rows in the chart panel. They are configured per-task through the `Note` field mapping.

```razor
<GanttTaskFields Id="TaskID" Name="TaskName" StartDate="StartDate"
                 Duration="Duration" Notes="Notes" ParentID="ParentID" />
```

The `Notes` field maps to a string property in your data model. When non-empty, a marker icon appears in the chart row. The content is shown in the edit dialog's Notes tab.

```csharp
public class TaskData
{
    public int TaskID { get; set; }
    public string TaskName { get; set; }
    public DateTime StartDate { get; set; }
    public string Duration { get; set; }
    public int? ParentID { get; set; }
    public string Notes { get; set; }  // Data marker note content
}
```

---

## Complete Example

```razor
@using Syncfusion.Blazor.Gantt

<SfGantt DataSource="@TaskCollection" Height="500px" Width="1000px">
    <GanttTaskFields Id="TaskID" Name="TaskName"
                     StartDate="StartDate" Duration="Duration"
                     Progress="Progress" ParentID="ParentID"
                     Notes="Notes" />

    <!-- Event Markers -->
    <GanttEventMarkers>
        <GanttEventMarker Day="@(new DateTime(2024, 04, 15))"
                          Label="Code Freeze"
                          CssClass="freeze-marker" />
        <GanttEventMarker Day="@(new DateTime(2024, 04, 30))"
                          Label="Release"
                          CssClass="release-marker" />
    </GanttEventMarkers>

    <!-- Labels with templates -->
    <GanttLabelSettings TValue="TaskData">
        <RightLabelTemplate>
            @{
                var task = context as TaskData;
            }
            <span style="font-size:11px; color:#4e73df;">
                @task.Progress%
            </span>
        </RightLabelTemplate>
        <BottomLabelTemplate>
            @{
                var task = context as TaskData;
            }
            @if (!string.IsNullOrEmpty(task.Owner))
            {
                <span style="font-size:10px; color:#888;">@task.Owner</span>
            }
        </BottomLabelTemplate>
    </GanttLabelSettings>
</SfGantt>

<style>
    .freeze-marker  .e-gantt-event-marker { border-left: 2px dashed #f6c23e; }
    .release-marker .e-gantt-event-marker { border-left: 3px solid #1cc88a; }
</style>

@code {
    private List<TaskData> TaskCollection = new()
    {
        new TaskData { TaskID = 1, TaskName = "Project", StartDate = new DateTime(2024, 04, 01) },
        new TaskData { TaskID = 2, TaskName = "Design",   Duration = "5",  Progress = 90, ParentID = 1, StartDate = new DateTime(2024, 04, 01), Owner = "Alice" },
        new TaskData { TaskID = 3, TaskName = "Build",    Duration = "10", Progress = 40, ParentID = 1, StartDate = new DateTime(2024, 04, 08), Owner = "Bob", Notes = "API integration in progress" },
        new TaskData { TaskID = 4, TaskName = "Testing",  Duration = "4",  Progress = 10, ParentID = 1, StartDate = new DateTime(2024, 04, 22), Owner = "Carol" }
    };

    public class TaskData
    {
        public int TaskID { get; set; }
        public string TaskName { get; set; }
        public DateTime StartDate { get; set; }
        public string Duration { get; set; }
        public int Progress { get; set; }
        public int? ParentID { get; set; }
        public string Owner { get; set; }
        public string Notes { get; set; }
    }
}
```

---

## Best Practices

- **Keep label text short** — long labels overlap adjacent taskbars; prefer `RightLabel` for progress only
- **Use `CssClass` on event markers** — allows per-marker styling without affecting all markers
- **Use `BottomLabel` sparingly** — it increases row height and may affect large datasets
- **Avoid templates for simple field display** — the string `LeftLabel="TaskName"` is more performant
- **Use `Notes` + data markers for task metadata** — avoids cluttering label areas with secondary info
- **Use `Top` to separate overlapping markers** — when multiple event markers are rendered on the same date without `Top`, they overlap at the same vertical position

---

## Troubleshooting

**Issue**: Event markers not rendering  
**Solution**: Verify the `Day` date falls within the Gantt's visible date range. Markers outside `ViewStartDate`/`ViewEndDate` won't show.

**Issue**: Label template shows `null` reference  
**Solution**: Cast `context` safely: `var task = context as TaskData;` and add null check `@if (task != null)`.

**Issue**: Both string property and template set for same label position  
**Solution**: Use one or the other. Setting both is undefined behavior — prefer template if custom rendering is needed.

**Issue**: `Notes` field doesn't show marker icon  
**Solution**: Ensure `Notes="Notes"` is mapped in `GanttTaskFields` and the data model property is non-null/non-empty.

---
