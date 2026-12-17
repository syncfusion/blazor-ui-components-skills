# Columns in Blazor Kanban Component

Kanban columns represent each stage of the workflow process. Column definitions serve as the schema for the Kanban board's `DataSource`.

## Single-Key Mapping

Map a single data value to a column using the `KeyField` property:

```cshtml
@using Syncfusion.Blazor.Kanban

<SfKanban TValue="TasksModel" KeyField="Status" DataSource="Tasks">
    <KanbanColumns>
        <KanbanColumn HeaderText="Backlog" KeyField="@(new List<string>() {"Open"})"></KanbanColumn>
        <KanbanColumn HeaderText="In Progress" KeyField="@(new List<string>() {"InProgress"})"></KanbanColumn>
        <KanbanColumn HeaderText="Testing" KeyField="@(new List<string>() {"Testing"})"></KanbanColumn>
        <KanbanColumn HeaderText="Done" KeyField="@(new List<string>() {"Close"})"></KanbanColumn>
    </KanbanColumns>
    <KanbanCardSettings HeaderField="Id" ContentField="Summary"></KanbanCardSettings>
</SfKanban>

@code {
    public class TasksModel
    {
        public string Id { get; set; }
        public string Title { get; set; }
        public string Status { get; set; }
        public string Summary { get; set; }
        public string Assignee { get; set; }
    }

    public List<TasksModel> Tasks = new List<TasksModel>()
    {
        new TasksModel { Id = "Task 1", Title = "BLAZ-29001", Status = "Open", Summary = "Analyze the new requirements gathered from the customer.", Assignee = "Nancy Davloio" },
        new TasksModel { Id = "Task 2", Title = "BLAZ-29002", Status = "InProgress", Summary = "Improve application performance", Assignee = "Andrew Fuller" },
        new TasksModel { Id = "Task 3", Title = "BLAZ-29003", Status = "Open", Summary = "Arrange a web meeting with the customer to get new requirements.", Assignee = "Janet Leverling" },
        new TasksModel { Id = "Task 4", Title = "BLAZ-29004", Status = "InProgress", Summary = "Fix the issues reported in the IE browser.", Assignee = "Janet Leverling" },
        new TasksModel { Id = "Task 5", Title = "BLAZ-29005", Status = "Review", Summary = "Fix the issues reported by the customer.", Assignee = "Steven walker" },
    };
}
```

> The `KeyField` property is required to render columns on the Kanban board.

## Multi-Key Mapping

Render a single column with multiple key values:

```cshtml
<KanbanColumn HeaderText="Backlog" KeyField="@(new List<string>() {"Open", "Validate"})"></KanbanColumn>
```

## Toggle Columns

Enable expand/collapse on columns with `AllowToggle`:

```cshtml
<SfKanban KeyField="Status" DataSource="Tasks">
    <KanbanColumns>
        <KanbanColumn HeaderText="Backlog" KeyField="@(new List<string>() {"Open"})" AllowToggle="true"></KanbanColumn>
        <KanbanColumn HeaderText="In Progress" KeyField="@(new List<string>() {"InProgress"})" AllowToggle="true"></KanbanColumn>
        <KanbanColumn HeaderText="Testing" KeyField="@(new List<string>() {"Testing"})" AllowToggle="true"></KanbanColumn>
        <KanbanColumn HeaderText="Done" KeyField="@(new List<string>() {"Close"})" AllowToggle="true"></KanbanColumn>
    </KanbanColumns>
    <KanbanCardSettings HeaderField="Id" ContentField="Summary"></KanbanCardSettings>
</SfKanban>
```

> By default, collapsed column width is `50px`.

## Initially Collapsed Column

Use `IsExpanded="false"` to render a column collapsed on load. Requires `AllowToggle="true"`:

```cshtml
<KanbanColumn HeaderText="Backlog" KeyField="@(new List<string>() {"Open"})" AllowToggle="true" IsExpanded="false"></KanbanColumn>
<KanbanColumn HeaderText="Testing" KeyField="@(new List<string>() {"Testing"})" AllowToggle="true" IsExpanded="false"></KanbanColumn>
```

## Header Template

Customize column headers using a `Template`:

```cshtml
<SfKanban TValue="TasksModel" KeyField="Status" DataSource="Tasks">
    <KanbanColumns>
        <KanbanColumn HeaderText="Backlog" KeyField="@(new List<string>() {"Open"})">
            <Template>
                @{
                    KanbanColumn column = (KanbanColumn)context;
                    <div class="header-template-wrap">
                        <div class="header-icon e-icons @column.KeyField[0]"></div>
                        <div class="header-text">@column.HeaderText</div>
                    </div>
                }
            </Template>
        </KanbanColumn>
    </KanbanColumns>
    <KanbanCardSettings HeaderField="Id" ContentField="Summary"></KanbanCardSettings>
</SfKanban>
```

## Stacked Headers

Group related columns under a common category:

```cshtml
<SfKanban KeyField="Status" DataSource="Tasks">
    <KanbanColumns>
        <KanbanColumn HeaderText="To Do" KeyField="@(new List<string>() {"Open"})"></KanbanColumn>
        <KanbanColumn HeaderText="In Progress" KeyField="@(new List<string>() {"InProgress"})"></KanbanColumn>
        <KanbanColumn HeaderText="Testing" KeyField="@(new List<string>() {"Testing"})"></KanbanColumn>
        <KanbanColumn HeaderText="Done" KeyField="@(new List<string>() {"Close"})"></KanbanColumn>
    </KanbanColumns>
    <KanbanStackedHeaders>
        <KanbanStackedHeader Text="To Do" KeyFields="@(new List<string>() {"Open"})"></KanbanStackedHeader>
        <KanbanStackedHeader Text="Development Phase" KeyFields="@(new List<string>() {"InProgress", "Testing"})"></KanbanStackedHeader>
        <KanbanStackedHeader Text="Done" KeyFields="@(new List<string>() {"Close"})"></KanbanStackedHeader>
    </KanbanStackedHeaders>
    <KanbanCardSettings HeaderField="Id" ContentField="Summary"></KanbanCardSettings>
</SfKanban>
```

## Non-String Key Values

`SfKanban.KeyField` can point to a card property of type `bool`, enum, `int`, `double`, `Guid`, `DateTime`, `DateOnly`, `TimeOnly`, or `object`, including nullable forms. Write each column key as a culture-invariant string that parses to the card value. `KanbanColumn.KeyField` stays a `List<string>`. A key that does not parse to the card value's type never matches.

```cshtml
@using Syncfusion.Blazor.Kanban

<SfKanban TValue="TasksModel" KeyField="Priority" DataSource="Tasks">
    <KanbanColumns>
        <KanbanColumn HeaderText="High" KeyField="@(new List<string>() {"1"})"></KanbanColumn>
        <KanbanColumn HeaderText="Normal" KeyField="@(new List<string>() {"2", "3"})"></KanbanColumn>
    </KanbanColumns>
    <KanbanCardSettings HeaderField="Id" ContentField="Summary"></KanbanCardSettings>
</SfKanban>

@code {
    public class TasksModel
    {
        public string Id { get; set; }
        public int Priority { get; set; }
        public string Summary { get; set; }
    }

    public List<TasksModel> Tasks = new List<TasksModel>()
    {
        new TasksModel { Id = "Task 1", Priority = 1, Summary = "Fix the login error." },
        new TasksModel { Id = "Task 2", Priority = 3, Summary = "Update the help page." },
    };
}
```

Key formats by type:

| Card property type | Example column key |
|--------------------|--------------------|
| `int`, `double` | `"1"`, `"1.5"` |
| `bool` | `"True"` or `"false"` (case-insensitive) |
| enum | Enum member name, such as `"InProgress"` (case-insensitive) |
| `Guid` | The GUID string |
| `DateTime`, `DateOnly` | `"2024-01-01"` |
| `TimeOnly` | `"08:00:00"` |
| `string` | The exact string value (case-sensitive) |

Swimlane `KeyField` values follow the same rules.

## Column Customization

Each `KanbanColumn` controls its own behavior and appearance. Column-level settings apply to the cards and header of that column only.

```cshtml
<KanbanColumns>
    <KanbanColumn HeaderText="Review"
                  KeyField="@(new List<string>() {"Review"})"
                  AllowEditing="false"
                  AllowDeleting="false"
                  ReadOnly="true"
                  Width="250px"
                  CssClass="review-column">
    </KanbanColumn>
    <KanbanColumn HeaderText="Done"
                  KeyField="@(new List<string>() {"Close"})"
                  ClipMode="ClipMode.Ellipsis"
                  CustomAttributes="@(new Dictionary<string, object>() { { "data-stage", "final" } })">
    </KanbanColumn>
</KanbanColumns>
```

| Property | Default | Effect |
|----------|---------|--------|
| `AllowEditing` | `true` | `false` stops the edit dialog from opening for cards in this column. |
| `AllowDeleting` | `true` | `false` stops cards in this column from being deleted. |
| `ReadOnly` | `false` | `true` stops cards from being dragged, dropped, edited, or deleted. Takes precedence over `AllowEditing` and `AllowDeleting`. |
| `Width` | `""` | Column width as a CSS length, such as `250px` or `25%`. Ignored when `AutoFit` is `true`. |
| `MinWidth` | `""` | Minimum column width. Also bounds the width from `AutoFit`. |
| `MaxWidth` | `""` | Maximum column width. Also bounds the width from `AutoFit`. |
| `AutoFit` | `false` | Sizes the column to its header and card content. |
| `ClipMode` | `Clip` | `Ellipsis` truncates overflowing card content with an ellipsis. Applies only when `AutoFit` is `false`. |
| `CssClass` | `""` | CSS classes added to the column header and content cells. |
| `CustomAttributes` | `null` | HTML attributes added to the column's content cells. Built-in attributes such as `data-key`, `role`, and `aria-label` are not overwritten. |

For sizing, resizing, and scrolling, see [dimensions.md](dimensions.md). For column reordering, see [drag-and-drop.md](drag-and-drop.md). For column sorting, see [sort.md](sort.md).

## Column Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `HeaderText` | string | Display text for the column header |
| `KeyField` | `List<string>` | One or more status values mapped to this column |
| `AllowToggle` | bool | Enables expand/collapse toggle icon |
| `IsExpanded` | bool | Controls initial expanded/collapsed state (requires `AllowToggle`) |
| `AllowAdding` | bool | Shows an add card button in the column |
| `ShowItemCount` | bool | Shows total card count in the column header |
| `MinCount` | int | Minimum WIP limit (see validation.md) |
| `MaxCount` | int | Maximum WIP limit (see validation.md) |
| `TransitionColumns` | `List<string>` | Restricts cards to only move to specified columns |
| `AllowDrop` | bool | Prevents cards from being dropped into this column |
| `AllowDrag` | bool | Prevents cards from being dragged from this column |
| `AllowColumnDragAndDrop` | bool | Default `true`. `false` keeps this column from being reordered. Requires `AllowColumnDragAndDrop` on `SfKanban`. |
| `AllowResizing` | bool | Default `true`. `false` keeps this column from being resized. Requires `AllowResizing` on `SfKanban`. |
| `AllowSorting` | bool | Default `true`. `false` disables sorting for this column. Requires `AllowSorting` on `SfKanban`. |
| `Index` | int | Position of the column on the board. This is not a sort order. |
| `AllowEditing` | bool | Default `true`. `false` stops the edit dialog for cards in this column. |
| `AllowDeleting` | bool | Default `true`. `false` stops cards in this column from being deleted. |
| `ReadOnly` | bool | Default `false`. `true` blocks drag, drop, edit, and delete for cards in this column. |
| `Width` | string | Column width as a CSS length. Ignored when `AutoFit` is `true`. |
| `MinWidth` | string | Minimum column width. |
| `MaxWidth` | string | Maximum column width. |
| `AutoFit` | bool | Default `false`. Sizes the column to its content. |
| `ClipMode` | `ClipMode` | Default `Clip`. `Ellipsis` applies only when `AutoFit` is `false`. |
| `CssClass` | string | CSS classes added to the column. |
| `CustomAttributes` | `Dictionary<string, object>?` | HTML attributes added to the column's content cells. |
