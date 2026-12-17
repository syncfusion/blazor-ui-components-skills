# Sources and Citations

## Table of Contents
- [Overview](#overview)
- [Attach Sources to a Prompt](#attach-sources-to-a-prompt)
- [AssistViewSource Properties](#assistviewsource-properties)
- [Citation Chips and the Sources Button](#citation-chips-and-the-sources-button)
- [Show or Hide Citations](#show-or-hide-citations)
- [Best Practices](#best-practices)

## Overview

A prompt can carry the sources that its response cites. In the response text, a number in square brackets such as `[1]` is a citation. The component renders each marker as a citation chip that shows the source domain. Hovering or clicking a chip opens a preview with the title, link and snippet. When the prompt has sources and the response is complete, a **Sources** button below the response lists all of them.

## Attach Sources to a Prompt

Set `Sources` on an `AssistViewPrompt` (`List<AssistViewSource?>?`). The response text can then contain `[n]` markers that match the `Index` of the sources.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 400px; width: 650px;">
    <SfAIAssistView Prompts="@prompts" PromptRequested="@PromptRequest"></SfAIAssistView>
</div>

@code {
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt()
        {
            Prompt = "What is Blazor?",
            Response = "Blazor is a .NET web framework that runs C# in the browser or on the server [1]. Components are reusable UI building blocks [2].",
            Sources = new List<AssistViewSource?>()
            {
                new AssistViewSource() { Title = "Blazor overview", Url = "https://learn.microsoft.com/aspnet/core/blazor", Domain = "learn.microsoft.com", Snippet = "Blazor lets you build interactive web UIs using C# instead of JavaScript.", Index = 1 },
                new AssistViewSource() { Title = "Blazor components", Url = "https://learn.microsoft.com/aspnet/core/blazor/components", Domain = "learn.microsoft.com", Snippet = "A component is a self-contained chunk of UI.", Index = 2 }
            }
        }
    };

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply.";
    }
}
```

When your AI service returns sources, set `args.Response` to the answer text with `[n]` markers, and store the matching `AssistViewSource` list on the prompt you create for the response.

## AssistViewSource Properties

| Property | Type | Description |
|----------|------|-------------|
| `Title` | `string?` | Title shown in the citation chip and the sources list. |
| `Url` | `string?` | Link of the source. |
| `Domain` | `string?` | Domain shown on the chip. When it is empty, the host of `Url` is shown. |
| `Snippet` | `string?` | Excerpt shown in the preview and the sources list. |
| `Index` | `int?` | One-based citation number. The position in the list is used when it is not set. |

## Citation Chips and the Sources Button

- A `[n]` marker in the response becomes a citation chip. The chip shows the `Domain` (or the host of `Url`).
- Hovering or clicking a chip shows a preview with `Title`, `Url` and `Snippet`.
- A **Sources** button appears below the response after it completes, when the prompt has sources. It lists all sources.

## Show or Hide Citations

`ShowCitations` (`bool`, default `true`) shows or hides the citation chips and the **Sources** button. Set it to `false` to hide them.

```cshtml
<SfAIAssistView ShowCitations="false" Prompts="@prompts" PromptRequested="@PromptRequest"></SfAIAssistView>
```

## Best Practices

1. **Match markers to `Index`** - keep each `[n]` in the response equal to a source `Index`, so the chip opens the right source.
2. **Set `Domain` explicitly** - when it is empty, the host of `Url` is used, which may not be the name you want to show.
3. **Keep `Snippet` short** - it is shown in both the preview and the sources list.
