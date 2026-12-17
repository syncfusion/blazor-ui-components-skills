# ER Entities in the Blazor Diagram

## Table of Contents

1. [What an entity is](#what-an-entity-is)
2. [Create an entity](#create-an-entity)
3. [Field properties](#field-properties)
4. [Entity layout](#entity-layout)
5. [Key and constraint indicators](#key-and-constraint-indicators)
6. [Add, insert, remove, and move fields](#add-insert-remove-and-move-fields)
7. [Collection change events](#collection-change-events)
8. [Edit an entity](#edit-an-entity)
9. [Select entities and fields](#select-entities-and-fields)
10. [Reorder fields](#reorder-fields)
11. [Limitations](#limitations)

## What an entity is

An entity represents a database table or object, such as Customer, Order, or Product. Its fields are the columns or attributes, such as CustomerID, Name, or Email. The component draws entities and fields. It does not create tables or read a database.

An entity has three parts:

- **Header** (`ERHeader`): holds the entity name.
- **Fields** (`ERField` items in the `Fields` collection of `ERShape`): one row per field, in display order.
- **Node** (`Node`): holds the position and the ID. Relationships refer to this ID.

## Create an entity

Set the node's `Shape` to an `ERShape`. Set the header name with `Header.Annotation.Content`. Add one `ERField` for each row.

The following example creates a `Customer` entity with three fields. `CustomerID` is the primary key and has the `NN` constraint.

```cshtml
@using Syncfusion.Blazor.Diagram

<SfDiagramComponent @ref="diagram" Height="600px" Width="100%" Nodes="@nodes">
</SfDiagramComponent>

@code {
    private SfDiagramComponent? diagram;
    private DiagramObjectCollection<Node> nodes = new DiagramObjectCollection<Node>();

    protected override void OnInitialized()
    {
        nodes.Add(new Node()
        {
            ID = "Customer",
            OffsetX = 250,
            OffsetY = 200,
            Shape = new ERShape()
            {
                Header = new ERHeader()
                {
                    Annotation = new ShapeAnnotation() { Content = "Customer" }
                },
                Fields = new DiagramObjectCollection<ERField>()
                {
                    new ERField()
                    {
                        ID = "customerId",
                        Name = "CustomerID",
                        DataType = "INT",
                        IsPrimaryKey = true,
                        Constraints = ERFieldConstraints.NotNull
                    },
                    new ERField()
                    {
                        ID = "email",
                        Name = "Email",
                        DataType = "VARCHAR(255)",
                        Constraints = ERFieldConstraints.NotNull | ERFieldConstraints.Unique
                    },
                    new ERField()
                    {
                        ID = "name",
                        Name = "Name",
                        DataType = "VARCHAR(100)"
                    }
                }
            }
        });
    }
}
```

Set the node `ID` to a stable value. Relationship connectors refer to it through `SourceID` and `TargetID`.

## Field properties

| Property | Description |
|---|---|
| `ID` | The field identifier. It must be unique within the entity. If it is empty, the component generates one when the field is added or loaded. |
| `Name` | The field name. It is shown as plain text. |
| `DataType` | The data type, such as `INT`. It is shown as plain text and is not checked. |
| `IsPrimaryKey` | When `true`, the key cell shows `PK`. |
| `IsForeignKey` | When `true`, the key cell shows `FK`. This flag is descriptive. It does not create a relationship. |
| `Constraints` | An `ERFieldConstraints` value. `NotNull` shows `NN`, and `Unique` shows `UQ`. The default is `None`. |
| `Height` | The row height in pixels. The default is 25. A value that is zero, negative, or not a finite number is drawn as 25. |
| `Style` | A `ShapeStyle` for the row. |
| `TextStyle` | A `TextStyle` for the row text, such as color, font size, or bold. |

Use `ERFieldConstraints.NotNull | ERFieldConstraints.Unique` to set both constraints on one field.

## Entity layout

- **Height:** The component calculates the entity height from the header height and all field rows. The header is 30 px by default. A value set on `Node.Height` is ignored.
- **Width:** The component calculates the entity width from the content. A value set on `Node.Width` is ignored.
- **Resizing:** Users can resize an entity only from its left and right edges. Vertical resizing is not supported.
- **Header height:** Change it with `Header.Height`.
- **Header style:** Change its fill and stroke with `Header.Style`.

Because width and height come from the content, change the header text, the field names, or the field heights to change the size of an entity.

## Key and constraint indicators

The component fills the key cell and the constraints cell with short text.

| Field state | Key cell | Constraints cell |
|---|---|---|
| Primary key only | `PK` | (empty) |
| Foreign key only | `FK` | (empty) |
| Primary key and foreign key | `PK, FK` | (empty) |
| Not null | (empty) | `NN` |
| Unique | (empty) | `UQ` |
| Not null and unique | (empty) | `NN, UQ` |

Set the flags to show the markers. The markers are labels. The component does not enforce keys or constraints.

## Add, insert, remove, and move fields

Change the fields with the methods of `DiagramObjectCollection<ERField>`.

- `Add` and `Insert` add a field.
- `Remove` and `RemoveAt` delete a field.
- `Move` changes the position of a field.

The diagram measures and redraws the entity after each change. Relationships of the entity stay attached.

```csharp
ERShape shape = (ERShape)nodes[0].Shape;
shape.Fields.Add(new ERField() { Name = "Phone", DataType = "VARCHAR(20)" });
shape.Fields.RemoveAt(shape.Fields.Count - 1);
shape.Fields.Move(shape.Fields.Count - 1, 0);
```

## Collection change events

The `CollectionChanging` event occurs before an item is added to or removed from an `ERShape` node collection. Use it to validate or customize the item. Set `args.Cancel` to `true` to cancel the change.

The `CollectionChanged` event occurs after the collection is updated.

```csharp
private void OnChanging(CollectionChangingEventArgs args)
{
    if (args.Element is Node { Shape: ERShape shape })
    {
        shape.Fields[shape.Fields.Count - 1].TextStyle = new TextStyle() { Color = "red", Bold = true };
    }
}

private void OnCollectionChanged(CollectionChangedEventArgs args)
{
    if (args.Element is Node { Shape: ERShape shape })
    {
        Console.WriteLine($"Collection action: {args.Action}, Field count: {shape.Fields.Count}");
    }
}
```

Check what `args.Element` holds for the action you handle. The sample above treats it as the `Node`. Test the handler with a real add and a real remove before you rely on it.

### Complete sample

The sample wires both events to `SfDiagramComponent`. It adds, removes, and moves fields. The log shows `CollectionChanging` before each change and `CollectionChanged` after it.

```cshtml
@using Syncfusion.Blazor.Diagram

<button class="e-btn" @onclick="AddField">Add field</button>
<button class="e-btn" @onclick="RemoveLastField">Remove last field</button>
<button class="e-btn" @onclick="MoveLastFieldToTop">Move last field to top</button>
<p>Last event: @log</p>

<SfDiagramComponent @ref="diagram" Height="560px" Width="100%" Nodes="@nodes"
                    CollectionChanging="OnChanging" CollectionChanged="OnChanged">
</SfDiagramComponent>

@code {
    private SfDiagramComponent? diagram;
    private DiagramObjectCollection<Node> nodes = new DiagramObjectCollection<Node>();
    private string log = "none";
    private int counter = 1;

    protected override void OnInitialized()
    {
        nodes.Add(new Node()
        {
            ID = "Customer",
            OffsetX = 250,
            OffsetY = 200,
            Shape = new ERShape()
            {
                Header = new ERHeader() { Annotation = new ShapeAnnotation() { Content = "Customer" } },
                Fields = new DiagramObjectCollection<ERField>()
                {
                    new ERField() { ID = "customerId", Name = "CustomerID", DataType = "INT", IsPrimaryKey = true },
                    new ERField() { ID = "name", Name = "Name", DataType = "VARCHAR(100)" }
                }
            }
        });
    }

    private ERShape? CustomerShape => nodes.FirstOrDefault(n => n.ID == "Customer")?.Shape as ERShape;

    private void AddField()
    {
        CustomerShape?.Fields.Add(new ERField() { Name = "Field" + counter++, DataType = "TEXT" });
    }

    private void RemoveLastField()
    {
        if (CustomerShape is { Fields.Count: > 0 } shape) shape.Fields.RemoveAt(shape.Fields.Count - 1);
    }

    private void MoveLastFieldToTop()
    {
        if (CustomerShape is { Fields.Count: > 1 } shape) shape.Fields.Move(shape.Fields.Count - 1, 0);
    }

    private void OnChanging(CollectionChangingEventArgs args)
    {
        if (args.Element is Node { Shape: ERShape shape } && shape.Fields.Count > 0)
        {
            ERField latest = shape.Fields[shape.Fields.Count - 1];
            latest.TextStyle = new TextStyle() { Color = "red", Bold = true };
        }
    }

    private void OnChanged(CollectionChangedEventArgs args)
    {
        if (args.Element is Node { Shape: ERShape shape })
        {
            log = $"CollectionChanged: {args.Action} ({shape.Fields.Count} fields)";
        }
    }
}
```

## Edit an entity

### Edit in place

Users can edit text directly. Double-click a cell to open an editor over it. The editable cells are:

- The header (entity name).
- The key, name, data type, and constraints cells of each field.
- The empty cell of an entity.

Press Enter, or move focus out of the editor, to save. Press Escape to cancel.

### Edit in code

Set the properties of the field. The entity redraws, and the change is recorded as one undo step.

```csharp
ERShape shape = (ERShape)nodes[0].Shape;
ERField field = shape.Fields[1];
field.Name = "FullName";
field.IsForeignKey = true;
```

## Select entities and fields

- Click the entity header to select the whole entity.
- Click a field row to select that field.

## Reorder fields

### Drag a field row

1. Select the field row.
2. Press the row and move the pointer.
3. A line shows where the row will drop.
4. Release the pointer to move the field there.

### Reorder in code

Call `Move` with the current index and the new index. The sample moves the last field to the first position.

```csharp
private void MoveLastFieldToTop()
{
    if (diagram.Nodes[0] is Node { Shape: ERShape shape })
    {
        shape.Fields.Move(shape.Fields.Count - 1, 0);
    }
}
```

## Limitations

- The component does not create database tables, SQL, or schemas. It does not reverse engineer a database.
- The foreign key flag is descriptive. It does not create a relationship.
- A data type is free text, and the component does not check it.
- An entity cannot be rotated.
- An entity height cannot be set. It comes from the header and the field rows.
- An entity can be resized only from its left and right edges.
