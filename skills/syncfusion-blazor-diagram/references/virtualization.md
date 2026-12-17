# Virtualization in the Blazor Diagram

This reference covers how to turn virtualization on, keep the default behaviour, switch it at runtime, use it with the Overview panel, and choose node sizes. It also lists what virtualization does not change.

## Contents
- How the constraint works
- Enable virtualization
- Toggle virtualization at runtime
- Complete example
- Overview panel
- Best practices
- Limitations

## How the constraint works

The diagram reads its behaviour from the `Constraints` property, a `DiagramConstraints` flags value. Virtualization is one flag: `DiagramConstraints.Virtualization`. It is not part of `DiagramConstraints.Default`. If you assign only the flag, you lose the other default constraints. Combine the two with the `|` operator:

```csharp
DiagramConstraints.Default | DiagramConstraints.Virtualization
```

## Enable virtualization

Set `Constraints` to the default flags plus `Virtualization`:

```csharp
private DiagramConstraints Constraints =
    DiagramConstraints.Default | DiagramConstraints.Virtualization;
```

Bind it to the component with `Constraints="@Constraints"`.

## Toggle virtualization at runtime

Change the flag on the existing value. Do not replace the whole value.

- To turn it on: `Constraints |= DiagramConstraints.Virtualization;`
- To turn it off: `Constraints &= ~DiagramConstraints.Virtualization;`

The `|=` operator adds the flag. The `&= ~` pair removes it and leaves the other flags unchanged.

## Complete example

This example creates 5,000 nodes in a 100-column grid. Two buttons turn virtualization on and off. Only the nodes near the viewport render when the flag is set, but all 5,000 nodes stay in the model.

```cshtml
@using Syncfusion.Blazor.Diagram
@using Syncfusion.Blazor.Buttons

<SfButton @onclick="EnableVirtualization">Enable Virtualization</SfButton>
<SfButton @onclick="DisableVirtualization">Disable Virtualization</SfButton>

<SfDiagramComponent @ref="Diagram"
                    Width="100%"
                    Height="600px"
                    Nodes="@Nodes"
                    Constraints="@Constraints">
</SfDiagramComponent>

@code {
    private SfDiagramComponent Diagram;

    private DiagramConstraints Constraints =
        DiagramConstraints.Default | DiagramConstraints.Virtualization;

    public DiagramObjectCollection<Node> Nodes { get; set; } = new();

    protected override void OnInitialized()
    {
        for (int i = 0; i < 5000; i++)
        {
            Nodes.Add(new Node()
            {
                ID = $"node{i}",
                OffsetX = (i % 100) * 150,
                OffsetY = (i / 100) * 100,
                Width = 80,
                Height = 40
            });
        }
    }

    private void EnableVirtualization()
    {
        Constraints |= DiagramConstraints.Virtualization;
    }

    private void DisableVirtualization()
    {
        Constraints &= ~DiagramConstraints.Virtualization;
    }
}
```

The example uses `Node` objects with `OffsetX` and `OffsetY` for position, and `Width` and `Height` for size. Use the same properties for your own nodes.

## Overview panel

The Overview shows the whole diagram at a small scale. With virtualization on, it draws two kinds of content:

- **Rendered elements:** These look the same as they do in the diagram.
- **Unrendered elements:** These appear as plain outlines. The outline uses the element's stored position, size, and path. The Overview does not create wrappers for them, which keeps the Overview fast.

Because outlines come from position, size, and path only, they do not show fill colour, text, or other styling. An outline shows where an element is. It does not show what the element looks like.

Without virtualization, the Overview draws the diagram as usual. Use the Overview to find regions of a large diagram, then scroll the main diagram to see the detail.

## Best practices

- **Use it for large diagrams.** Turn virtualization on for diagrams with hundreds or thousands of elements. Small diagrams gain little and do not need it.
- **Turn it on when performance is a problem.** Rendering speed, load time, memory use, and viewport responsiveness are the signs to watch.
- **Combine it with data binding and automatic layouts.** Virtualization reduces the cost of drawing, so bound data and generated layouts load faster.
- **Set accurate node sizes for templates.** Virtualization decides what to draw from each element's size. If a template draws larger than its declared size, the element is measured after it renders, which causes a short delay before it appears. Set `Width` and `Height` to match the template.

## Limitations

- **Rendering only.** Virtualization changes what is drawn. It does not remove elements from the diagram model. Code that reads or changes `Nodes` and `Connectors` still sees every element.
- **Elements stay in memory after they leave the viewport.** For performance, a rendered element that scrolls out of view is kept internally.
- **Template measurement delay.** Template content that exceeds its declared size appears after a short delay. Fix this by declaring the correct size, as described above.
- **Overview shows outlines only.** Unrendered elements in the Overview lack fill, text, and other styling.