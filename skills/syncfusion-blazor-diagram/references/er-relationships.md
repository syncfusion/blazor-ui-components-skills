# ER Relationships in the Blazor Diagram

## Table of Contents

1. [What a relationship is](#what-a-relationship-is)
2. [Relationship properties](#relationship-properties)
3. [Multiplicity types](#multiplicity-types)
4. [Create a relationship](#create-a-relationship)
5. [Change a relationship](#change-a-relationship)
6. [Routing](#routing)
7. [Symbol palette](#symbol-palette)
8. [Common mistakes](#common-mistakes)
9. [Limitations](#limitations)

## What a relationship is

A relationship shows how one entity links to another. In the component, a relationship is a `Connector` with an `ERConnectorShape` as its `Shape`. The connector's `SourceID` and `TargetID` hold the IDs of the two entities. Those IDs are the node IDs from `er-entities.md`.

The `ERConnectorShape` replaces the default source and target decorators of the connector. It draws the Crow's Foot symbols at each end.

## Relationship properties

| Property | Description |
|---|---|
| `RelationshipType` | An `ERRelationshipType`. `ERRelationshipType.NonIdentifying` is the default and draws a dashed line. `ERRelationshipType.Identifying` draws a solid line. |
| `Multiplicity` | An `ERMultiplicity` that sets the symbol at each end. Its `Source` property sets the symbol at the source end. Its `Target` property sets the symbol at the target end. |

The two ends are independent. Any multiplicity value can pair with any other value.

## Multiplicity types

Each end uses an `ERMultiplicityType`. The default is `ERMultiplicityType.One`. The symbols follow Crow's Foot notation.

| Type | Meaning | Example |
|---|---|---|
| `One` | A single participation marker | A customer has one primary account |
| `OneAndOnlyOne` | Mandatory, exactly one | A user has exactly one profile |
| `Many` | Multiple instances | A customer has many orders |
| `ZeroOrOne` | Optional, at most one | An employee has zero or one badge |
| `OneOrMany` | Mandatory, one or more | A department has one or more employees |
| `ZeroOrMany` | Optional, any number | A customer has zero or more wish-list items |

`Source` sets the symbol at the source entity end, and `Target` sets the symbol at the target entity end.

## Create a relationship

The example connects `Customer` and `Order`. A customer has zero or more orders, and each order has exactly one customer. The source end is `Customer` with `ERMultiplicityType.One`. The target end is `Order` with `ERMultiplicityType.ZeroOrMany`.

Both entities are defined here so the example runs on its own.

```cshtml
@using Syncfusion.Blazor.Diagram

<SfDiagramComponent Height="600px" Width="100%" Nodes="@nodes" Connectors="@connectors">
</SfDiagramComponent>

@code {
    private DiagramObjectCollection<Node> nodes = new DiagramObjectCollection<Node>();
    private DiagramObjectCollection<Connector> connectors = new DiagramObjectCollection<Connector>();

    protected override void OnInitialized()
    {
        nodes.Add(new Node()
        {
            ID = "Customer",
            OffsetX = 200,
            OffsetY = 200,
            Shape = new ERShape()
            {
                Header = new ERHeader() { Annotation = new ShapeAnnotation() { Content = "Customer" } },
                Fields = new DiagramObjectCollection<ERField>()
                {
                    new ERField() { ID = "customerId", Name = "CustomerID", DataType = "INT", IsPrimaryKey = true }
                }
            }
        });

        nodes.Add(new Node()
        {
            ID = "Order",
            OffsetX = 600,
            OffsetY = 350,
            Shape = new ERShape()
            {
                Header = new ERHeader() { Annotation = new ShapeAnnotation() { Content = "Order" } },
                Fields = new DiagramObjectCollection<ERField>()
                {
                    new ERField() { ID = "orderId", Name = "OrderID", DataType = "INT", IsPrimaryKey = true },
                    new ERField() { ID = "customerRef", Name = "CustomerID", DataType = "INT", IsForeignKey = true }
                }
            }
        });

        connectors.Add(new Connector()
        {
            ID = "customerOrder",
            SourceID = "Customer",
            TargetID = "Order",
            Type = ConnectorSegmentType.Orthogonal,
            Shape = new ERConnectorShape()
            {
                RelationshipType = ERRelationshipType.NonIdentifying,
                Multiplicity = new ERMultiplicity()
                {
                    Source = ERMultiplicityType.One,
                    Target = ERMultiplicityType.ZeroOrMany
                }
            }
        });
    }
}
```

Note that the `customerRef` field carries `IsForeignKey = true`. The flag only changes the label. The connector draws the link.

## Change a relationship

Set the property on the shape. The relationship redraws in place.

```csharp
ERConnectorShape relation = (ERConnectorShape)connectors[0].Shape;
relation.RelationshipType = ERRelationshipType.Identifying;
relation.Multiplicity.Target = ERMultiplicityType.OneOrMany;
```

## Routing

Set `Connector.Type` to choose the route. The example uses `ConnectorSegmentType.Orthogonal`, which draws right-angle segments. This is the usual choice for table diagrams.

## Symbol palette

A symbol palette can hold entity and relationship symbols. The user drags a symbol onto the diagram to make a copy. The copy gets a new ID and its own fields. Changing the copy does not change the symbol in the palette.

The palette setup is not covered by the source documentation for this skill. Check the Syncfusion palette documentation for the setup steps.

## Common mistakes

- **Connector does not appear.** Check that `SourceID` and `TargetID` match the node `ID` values exactly. The IDs are case-sensitive.
- **Relationship line is dashed when a solid line was expected.** The default is `NonIdentifying`. Set `RelationshipType = ERRelationshipType.Identifying` for a solid line.
- **Symbols are wrong at one end.** `Source` and `Target` are separate. Set each end on its own property.
- **Expecting the foreign key flag to draw a link.** The flag only shows `FK`. Add a `Connector` for the link.
- **Expecting the data type to be checked.** `DataType` is a label. Mismatched types between a foreign key and its primary key are not reported.

## Limitations

- The component does not generate SQL or schemas, and it does not reverse engineer a database.
- The foreign key flag does not create a relationship.
- The component does not validate data types.
- An entity cannot be rotated.
- An entity height cannot be set, and entities resize only from their left and right edges.
