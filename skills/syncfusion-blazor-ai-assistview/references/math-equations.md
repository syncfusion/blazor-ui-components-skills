# Math Equations

## Table of Contents
- [Overview](#overview)
- [Writing Math in Responses](#writing-math-in-responses)
- [Delimiters](#delimiters)
- [Example](#example)
- [Best Practices](#best-practices)

## Overview

AI responses often contain formulas. The AI AssistView renders LaTeX math in responses with KaTeX, so equations appear as formatted mathematics instead of raw markup. No property is needed to enable it.

## Writing Math in Responses

Write math in LaTeX inside the response text. The component renders it with KaTeX.

## Delimiters

| Type | Delimiter | Example |
|------|-----------|---------|
| Inline | `$...$` | `$ax^2 + bx + c = 0$` |
| Display (block) | `$$...$$` on their own lines | `$$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} $$` |
| Inline (alternative) | `\(...\)` | `\(E = mc^2\)` |
| Display (alternative) | `\[...\]` | `\[ \sum_{i=1}^{n} i = \frac{n(n+1)}{2} \]` |

A `$...$` pair whose content is only a number with an optional sign and decimal part, such as `$5$` or `$-12.50$`, is treated as currency and is shown as typed, not rendered as math. Write `$` amounts such as `$5 and $10` only with that rule in mind: the text between the two `$` signs is not a bare number, so it is rendered as math.

## Example

The sample returns a response with inline and display equations. Each response is a C# raw string literal (`"""`), so backslashes in LaTeX such as `\frac` are kept as written.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 400px; width: 650px;">
    <SfAIAssistView PromptSuggestions="@promptSuggestions"
                    PromptRequested="@OnPromptRequested"
                    ResponseStopped="@OnResponseStopped">
    </SfAIAssistView>
</div>

@code {
    private CancellationTokenSource? activeRequest;

    private List<string> promptSuggestions { get; set; } = new()
    {
        "Derive the quadratic formula",
        "Explain the Fourier transform with its formula"
    };

    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        activeRequest?.Cancel();

        var request = new CancellationTokenSource();
        activeRequest = request;
        await Task.Delay(300, request.Token);
        args.Response = GetMathResponse(args.Prompt);
    }

    private Task OnResponseStopped(ResponseStoppedEventArgs args)
    {
        activeRequest?.Cancel();
        return Task.CompletedTask;
    }

    private static string GetMathResponse(string prompt)
    {
        if (prompt.Contains("quadratic", StringComparison.OrdinalIgnoreCase))
        {
            return """
                For the equation $ax^2 + bx + c = 0$, the solutions are:

                $$
                x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
                $$
                """;
        }

        return """
            The Fourier transform of $f(t)$ is:

            $$
            F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-i\omega t}\,dt
            $$
            """;
    }
}
```

## Best Practices

1. **Use raw string literals for math** - `"""` keeps the backslashes of LaTeX. A normal string needs every `\` escaped.
2. **Match the delimiters** - close every `$` and `$$` pair in the same response.
3. **Cancel stale requests** - cancel the previous `CancellationTokenSource` when a new prompt or a stop arrives, as the sample does.
