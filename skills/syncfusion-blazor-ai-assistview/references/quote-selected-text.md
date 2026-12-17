# Quote Selected Text

## Table of Contents
- [Overview](#overview)
- [Add a Quote](#add-a-quote)
- [QuoteAdded Event](#quoteadded-event)
- [QuoteAddedEventArgs Properties](#quoteaddedeventargs-properties)
- [Quote in the Prompt Request](#quote-in-the-prompt-request)
- [Best Practices](#best-practices)

## Overview

Users can quote part of a response in their next prompt. When text is selected in a response, a floating quote button appears next to the selection. Clicking the button, or pressing <kbd>Alt</kbd> + <kbd>Q</kbd>, adds the selected text as a quote above the prompt input. The user can remove the quote before sending. When the prompt is sent, the quoted text is sent with it.

## Add a Quote

No property is needed to turn quoting on. Select text in a response, then click the floating quote button or press <kbd>Alt</kbd>+<kbd>Q</kbd>.

## QuoteAdded Event

`QuoteAdded` (`EventCallback<QuoteAddedEventArgs>`) is raised when a quote is added.

## QuoteAddedEventArgs Properties

| Property | Type | Description |
|----------|------|-------------|
| `QuotedText` | `string` | The text selected by the user. |
| `MessageId` | `string` | Identifier of the message that contains the quoted text. |
| `CharacterCount` | `int` | Number of characters in the quoted text. |

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 400px; width: 650px;">
    <SfAIAssistView Prompts="@prompts" QuoteAdded="@OnQuoteAdded" PromptRequested="@PromptRequest"></SfAIAssistView>
</div>

<p>@status</p>

@code {
    private string status = "Select text in the response and press Alt+Q.";
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence." }
    };

    private void OnQuoteAdded(QuoteAddedEventArgs args)
    {
        status = $"Quoted {args.CharacterCount} characters: {args.QuotedText}";
    }

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = string.IsNullOrEmpty(args.Quote)
            ? "This is a fixed reply."
            : $"You quoted: {args.Quote}";
    }
}
```

## Quote in the Prompt Request

The quoted text is sent with the prompt:

- `AssistViewPromptRequestedEventArgs.Quote` (`string`) in the `PromptRequested` event.
- `AssistViewPrompt.Quote` (`string`) on the prompt in the `Prompts` collection.

Use it to add the quoted text to the context sent to your AI service. It is an empty string when no quote was added.

## Best Practices

1. **Check `Quote` before use** - it is empty when the prompt has no quote.
2. **Use `QuoteAdded` for UI feedback only** - the text is also sent with the prompt, so do not store it separately unless you need to.
