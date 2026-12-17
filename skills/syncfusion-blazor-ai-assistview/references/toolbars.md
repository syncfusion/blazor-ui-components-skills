````markdown
# Toolbars Customization

## Table of Contents
- [Overview](#overview)
- [Prompt Toolbar](#prompt-toolbar)
- [Response Toolbar](#response-toolbar)
  - [Answer feedback](#answer-feedback)
- [Footer Toolbar](#footer-toolbar)
  - [Item alignment (left/right)](#item-alignment-left-right)
- [Custom Toolbar Items](#custom-toolbar-items)
- [Toolbar Events](#toolbar-events)
- [Common Patterns](#common-patterns)

## Overview

The AI AssistView component supports three types of toolbars to enhance user interaction:

1. **Prompt Toolbar** - Actions available for user prompts (edit, copy, regenerate)
2. **Response Toolbar** - Actions available for AI responses (copy, like, dislike, regenerate)
3. **Footer Toolbar** - Additional actions in the footer area (settings, help, feedback)

Each toolbar can be customized with built-in or custom items.

## Prompt Toolbar

The `PromptToolbar` appears next to each user prompt in the conversation, providing quick actions like copying or editing the prompt.

### Basic Prompt Toolbar

```csharp
@using Syncfusion.Blazor.InteractiveChat

<div style="height: 400px;">
    <SfAIAssistView PromptRequested="@OnPromptRequested">
        <AssistViews>
            <AssistView Header="AI Assistant">
                <PromptToolbar>
                    <PromptToolbarItems>
                        <PromptToolbarItem 
                            IconCss="e-icons e-copy" 
                            Tooltip="Copy Prompt"
                            Text="Copy">
                        </PromptToolbarItem>
                        <PromptToolbarItem 
                            IconCss="e-icons e-edit" 
                            Tooltip="Edit Prompt"
                            Text="Edit">
                        </PromptToolbarItem>
                    </PromptToolbarItems>
                </PromptToolbar>
            </AssistView>
        </AssistViews>
    </SfAIAssistView>
</div>

@code {
    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>Response content</div>";
    }
}
```

### PromptToolbarItem Properties

| Property | Type | Description |
|----------|------|-------------|
| `IconCss` | `string` | CSS class for toolbar item icon |
| `Text` | `string` | Display text for toolbar item |
| `Tooltip` | `string` | Tooltip text shown on hover |
| `Visible` | `bool` | Controls item visibility |
| `Disabled` | `bool` | Controls item enabled state |
| `Type` | `ItemType` | Item type: `Button` (default), `Separator`, `Spacer` or `Input` |
| `Align` | `ItemAlign` | Alignment of the item within the toolbar: `Left`, `Center` or `Right`. Default `Right`. |
| `TabIndex` | `int` | Tab key order. Default `-1` (not in Tab navigation). A positive value enables Tab navigation. |
| `CssClass` | `string` | Custom CSS class added to the item. Default empty. |
| `Template` | `RenderFragment` | Custom template for item rendering |

## Response Toolbar

The `ResponseToolbar` appears next to each AI response, providing actions like copying, rating, or regenerating responses.

### Basic Response Toolbar

```csharp
@using Syncfusion.Blazor.InteractiveChat

<div style="height: 400px;">
    <SfAIAssistView PromptRequested="@OnPromptRequested">
        <AssistViews>
            <AssistView Header="AI Assistant">
                <ResponseToolbar>
                    <ResponseToolbarItems>
                        <ResponseToolbarItem 
                            IconCss="e-icons e-copy" 
                            Tooltip="Copy Response"
                            Text="Copy">
                        </ResponseToolbarItem>
                        <ResponseToolbarItem 
                            IconCss="e-icons e-assist-like" 
                            Tooltip="Like Response"
                            Text="Like">
                        </ResponseToolbarItem>
                        <ResponseToolbarItem 
                            IconCss="e-icons e-assist-dislike" 
                            Tooltip="Dislike Response"
                            Text="Dislike">
                        </ResponseToolbarItem>
                        <ResponseToolbarItem 
                            IconCss="e-icons e-refresh" 
                            Tooltip="Regenerate Response"
                            Text="Regenerate">
                        </ResponseToolbarItem>
                    </ResponseToolbarItems>
                </ResponseToolbar>
            </AssistView>
        </AssistViews>
    </SfAIAssistView>
</div>

@code {
    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>AI generated response content</div>";
    }
}
```

### ResponseToolbarItem Properties

| Property | Type | Description |
|----------|------|-------------|
| `IconCss` | `string` | CSS class for toolbar item icon |
| `Text` | `string` | Display text for toolbar item |
| `Tooltip` | `string` | Tooltip text shown on hover |
| `Visible` | `bool` | Controls item visibility |
| `Disabled` | `bool` | Controls item enabled state |
| `Type` | `ItemType` | Item type: `Button` (default), `Separator`, `Spacer` or `Input` |
| `Align` | `ItemAlign` | Alignment of the item within the toolbar: `Left`, `Center` or `Right`. Default `Right`. |
| `TabIndex` | `int` | Tab key order. Default `-1` (not in Tab navigation). A positive value enables Tab navigation. |
| `CssClass` | `string` | Custom CSS class added to the item. Default empty. |
| `Template` | `RenderFragment` | Custom template for item rendering |

### Regenerate responses

The AI AssistView allows users to `regenerate` responses to request a new response for the same prompt. The navigation buttons with `previous` and `next` buttons are rendered along with a response index indicator (e.g., `1 / 3`) allowing users to navigate between all regenerated responses for the prompt.

> The navigation UI appears automatically once more than one response is available for a prompt either regenerated or preloaded using the `RegeneratedResponses` property in the `Prompts` collection.

#### Adding regenerate item

You can enable the regenerate button by adding the `e-assist-regenerate` icon to the `ResponseToolbarItem` tag directive within the `ResponseToolbar`.

#### Adding regenerated response

When regenerated, it triggers the `PromptRequested` event with the existing prompt, enabling you to call your preferred AI service again and update the response using the `Response` property of the event args.

In the following example, AI AssistView component rendered with the built-in `regenerate` toolbar item in the response toolbar.

```cshtml
@using Syncfusion.Blazor.InteractiveChat
<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView Prompts="@prompts" PromptRequested="@PromptRequest">
        <ResponseToolbar>
            <ResponseToolbarItem IconCss="e-icons e-assist-copy" Tooltip="Copy"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-like" Tooltip="Like"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-dislike" Tooltip="Need Improvement"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-regenerate" Tooltip="Regenerate"></ResponseToolbarItem>
        </ResponseToolbar>
    </SfAIAssistView>
</div>
@code {
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence, enabling machines to mimic human intelligence for tasks such as learning, problem-solving, and decision-making." }
    };
    private List<string> regenerateResponses = new List<string>()
    {
        "AI, or Artificial Intelligence, refers to the simulation of human intelligence in machines programmed to think and learn like humans.",
        "Artificial Intelligence is the development of computer systems capable of performing tasks that typically require human intelligence.",
        "AI is a branch of computer science focused on building machines that can perform tasks requiring human-like intelligence."
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var isRegenerate = prompts.Any(p => p.Prompt == args.Prompt);
        args.Response = isRegenerate
            ? regenerateResponses[new Random().Next(regenerateResponses.Count)]
            : "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
    }
}
```

#### Pre-loading regenerated responses

You can use the `RegeneratedResponses` property in the `Prompts` collection to pre-load multiple responses for a prompt at the initial render, without requiring the user to trigger the regenerate action. Users can navigate between the pre-loaded responses using the `previous` and `next` buttons in the response navigation UI.

In the following example, the `RegeneratedResponses` property is used to pre-load multiple responses for a prompt.

```cshtml
@using Syncfusion.Blazor.InteractiveChat
<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView Prompts="@prompts" PromptRequested="@PromptRequest">
        <ResponseToolbar>
            <ResponseToolbarItem IconCss="e-icons e-assist-copy" Tooltip="Copy"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-like" Tooltip="Like"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-dislike" Tooltip="Need Improvement"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-regenerate" Tooltip="Regenerate"></ResponseToolbarItem>
        </ResponseToolbar>
    </SfAIAssistView>
</div>
@code {
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt()
        {
            Prompt = "What is AI?",
            Response = "AI stands for Artificial Intelligence, enabling machines to mimic human intelligence for tasks such as learning, problem-solving, and decision-making.",
            RegeneratedResponses = new List<string>()
            {
                "AI, or Artificial Intelligence, refers to the simulation of human intelligence in machines programmed to think and learn like humans.",
                "Artificial Intelligence is the development of computer systems capable of performing tasks that typically require human intelligence.",
                "AI is a branch of computer science focused on building machines that can perform tasks requiring human-like intelligence."
            }
        }
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
    }
}
```

### Answer feedback

The built-in `like` and `dislike` items let users rate a response. `EnableFeedback` (`bool`, default `true`) shows or hides them. When you define your own response toolbar, add the `e-assist-like` and `e-assist-dislike` icons to `ResponseToolbarItem` to show the items.

Clicking `like` marks the response as helpful; clicking it again removes the rating. Clicking `dislike` opens a form with reason chips and a comment box. The reason ids are `notFactual`, `wrongTool`, `tooLong` and `formatting`.

The rating is stored on the prompt in the `Prompts` collection:

| Property | Type | Description |
|----------|------|-------------|
| `IsResponseHelpful` | `bool?` | `true` for like, `false` for dislike, `null` when the response is not rated. |
| `FeedbackReasons` | `List<string>?` | The reason ids selected on a dislike. |
| `FeedbackComment` | `string?` | The comment entered on a dislike. |

`AgentFeedback.Positive` and `AgentFeedback.Negative` are the rating values `positive` and `negative`. `FeedbackDraft` holds the unsent reason selection and comment of the open form.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button @onclick="ShowFeedback">Show feedback</button>
    <SfAIAssistView Prompts="@prompts" PromptRequested="@PromptRequest">
        <ResponseToolbar>
            <ResponseToolbarItem IconCss="e-icons e-assist-copy" Tooltip="Copy"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-like" Tooltip="Like"></ResponseToolbarItem>
            <ResponseToolbarItem IconCss="e-icons e-assist-dislike" Tooltip="Dislike"></ResponseToolbarItem>
        </ResponseToolbar>
    </SfAIAssistView>
</div>

<p>@summary</p>

@code {
    private string summary = string.Empty;
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence, enabling machines to mimic human intelligence for tasks such as learning, problem-solving, and decision-making." }
    };

    private void ShowFeedback()
    {
        var prompt = prompts[0];
        summary = prompt.IsResponseHelpful switch
        {
            true => "Helpful",
            false => $"Not helpful. Reasons: {string.Join(", ", prompt.FeedbackReasons ?? new List<string>())}. Comment: {prompt.FeedbackComment}",
            _ => "Not rated"
        };
    }

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply.";
    }
}
```

### Item type, tab navigation and CSS class

The `Type`, `TabIndex`, `CssClass` and `Align` properties are listed in the item property tables above. Use `ItemType.Spacer` to push items apart. A `TabIndex` of `0` or a negative value leaves the item out of Tab navigation, so arrow keys move between items.

```csharp
<AssistViewToolbar ItemClicked="ToolbarItemClicked">
    <AssistViewToolbarItem Type="ItemType.Spacer"></AssistViewToolbarItem>
    <AssistViewToolbarItem Type="ItemType.Button" IconCss="e-icons e-refresh" TabIndex="1"></AssistViewToolbarItem>
</AssistViewToolbar>
```

### Toolbar width and position

- `Width` on `PromptToolbar` and `ResponseToolbar` sets the toolbar width (`string`, default `"auto"`), for example `<PromptToolbar Width="100px">`.
- `ToolbarPosition` on `AssistViewFooterToolbar` places footer items. `Bottom` (default) renders them in a dedicated footer area; `Inline` renders them inline with the prompt input.

### Item click events

The footer toolbar raises `ItemClick`. The header toolbar, prompt toolbar and response toolbar raise `ItemClicked`.

## Footer Toolbar

The `AssistViewFooterToolbar` appears at the bottom of the component, providing global actions and settings.

### Basic Footer Toolbar

```csharp
@using Syncfusion.Blazor.InteractiveChat

<div style="height: 400px;">
    <SfAIAssistView PromptRequested="@OnPromptRequested">
        <AssistViewFooterToolbar>
            <AssistViewFooterToolbarItems>
                <AssistViewFooterToolbarItem 
                    IconCss="e-icons e-settings" 
                    Tooltip="Settings"
                    Text="Settings"
                    Alignment="Left">
                </AssistViewFooterToolbarItem>
                <AssistViewFooterToolbarItem 
                    IconCss="e-icons e-help" 
                    Tooltip="Help"
                    Text="Help"
                    Alignment="Right">
                </AssistViewFooterToolbarItem>
                <AssistViewFooterToolbarItem 
                    IconCss="e-icons e-feedback" 
                    Tooltip="Feedback"
                    Text="Feedback"
                    Alignment="Right">
                </AssistViewFooterToolbarItem>
            </AssistViewFooterToolbarItems>
        </AssistViewFooterToolbar>
    </SfAIAssistView>
</div>

@code {
    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>Response content</div>";
    }
}
```

### FooterToolbarItem Properties

| Property | Type | Description |
|----------|------|-------------|
| `IconCss` | `string` | CSS class for toolbar item icon |
| `Text` | `string` | Display text for toolbar item |
| `Tooltip` | `string` | Tooltip text shown on hover |
| `Alignment` | `string` | Alignment ("Left", "Right", "Center") |
| `Visible` | `bool` | Controls item visibility |
| `Disabled` | `bool` | Controls item enabled state |
| `Type` | `ItemType` | Item type: `Button` (default), `Separator`, `Spacer` or `Input` |
| `Align` | `ItemAlign` | Alignment of the item within the toolbar: `Left`, `Center` or `Right`. Default `Right`. |
| `TabIndex` | `int` | Tab key order. Default `-1` (not in Tab navigation). A positive value enables Tab navigation. |
| `CssClass` | `string` | Custom CSS class added to the item. Default empty. |
| `Template` | `RenderFragment` | Custom template for item rendering |

### Item alignment (left/right)

You can use the [Align](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewFooterToolbarItem.html#Syncfusion_Blazor_InteractiveChat_AssistViewFooterToolbarItem_Align) property of `AssistViewFooterToolbarItem` to align the item to the `Left` or `Right` side of the footer. The value comes from the `ItemAlign` enum in `Syncfusion.Blazor.Navigations` (e.g. `ItemAlign.Left`). The default alignment is `ItemAlign.Left`.

```cshtml

@using Syncfusion.Blazor.InteractiveChat
@using Syncfusion.Blazor.Navigations

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView PromptRequested="PromptRequest" Prompts="@prompts">
        <AssistViewFooterToolbar ToolbarPosition="ToolbarPosition.Bottom">
            <AssistViewFooterToolbarItem IconCss="e-icons e-assistview-icon" Align="ItemAlign.Left"></AssistViewFooterToolbarItem>
        </AssistViewFooterToolbar>
    </SfAIAssistView>
</div>

@code {
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt() { Prompt = "What is AI?", Response = "<div>AI stands for Artificial Intelligence, enabling machines to mimic human intelligence for tasks such as learning, problem-solving, and decision-making.</div>" }
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}

```

![Blazor AI AssistView Footer Toolbar custom item](./images/footer-toolbar-item.webp)

> **Note:** `Align` is part of `Syncfusion.Blazor.Navigations`, so add `@using Syncfusion.Blazor.Navigations;` to the component. To align an item to the right instead, set `Align="ItemAlign.Right"`.

## Custom Toolbar Items

### Using Custom Icons

```csharp
@using Syncfusion.Blazor.InteractiveChat

<!-- Include Font Awesome if using custom icons -->
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet" />

<div style="height: 400px;">
    <SfAIAssistView PromptRequested="@OnPromptRequested">
        <AssistViews>
            <AssistView Header="AI Assistant">
                <ResponseToolbar>
                    <ResponseToolbarItems>
                        <!-- Syncfusion icons -->
                        <ResponseToolbarItem 
                            IconCss="e-icons e-copy" 
                            Tooltip="Copy">
                        </ResponseToolbarItem>
                        
                        <!-- Font Awesome icons -->
                        <ResponseToolbarItem 
                            IconCss="fas fa-bookmark" 
                            Tooltip="Save">
                        </ResponseToolbarItem>
                        <ResponseToolbarItem 
                            IconCss="fas fa-share" 
                            Tooltip="Share">
                        </ResponseToolbarItem>
                        
                        <!-- Bootstrap icons -->
                        <ResponseToolbarItem 
                            IconCss="bi bi-download" 
                            Tooltip="Download">
                        </ResponseToolbarItem>
                    </ResponseToolbarItems>
                </ResponseToolbar>
            </AssistView>
        </AssistViews>
    </SfAIAssistView>
</div>

@code {
    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>Response content</div>";
    }
}
```

### Custom Templates

Create completely custom toolbar items using templates:

```csharp
@using Syncfusion.Blazor.InteractiveChat

<div style="height: 400px;">
    <SfAIAssistView PromptRequested="@OnPromptRequested">
        <AssistViews>
            <AssistView Header="AI Assistant">
                <ResponseToolbar>
                    <ResponseToolbarItems>
                        <!-- Standard item -->
                        <ResponseToolbarItem 
                            IconCss="e-icons e-copy" 
                            Tooltip="Copy">
                        </ResponseToolbarItem>
                        
                        <!-- Custom template item -->
                        <ResponseToolbarItem>
                            <Template>
                                <button class="btn btn-sm btn-primary" @onclick="HandleCustomAction">
                                    <i class="e-icons e-star"></i> Rate
                                </button>
                            </Template>
                        </ResponseToolbarItem>
                    </ResponseToolbarItems>
                </ResponseToolbar>
            </AssistView>
        </AssistViews>
    </SfAIAssistView>
</div>

@code {
    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>Response content</div>";
    }

    private void HandleCustomAction()
    {
        Console.WriteLine("Custom action triggered");
    }
}
```

## Toolbar Events

Handle toolbar item clicks to implement custom functionality:

```csharp
@using Syncfusion.Blazor.InteractiveChat
@inject IJSRuntime JS

<div style="height: 400px;">
    <SfAIAssistView 
        PromptRequested="@OnPromptRequested"
        ToolbarItemClicked="@OnToolbarItemClicked">
        <AssistViews>
            <AssistView Header="AI Assistant">
                <ResponseToolbar>
                    <ResponseToolbarItems>
                        <ResponseToolbarItem 
                            Name="copy"
                            IconCss="e-icons e-copy" 
                            Tooltip="Copy Response">
                        </ResponseToolbarItem>
                        <ResponseToolbarItem 
                            Name="like"
                            IconCss="e-icons e-assist-like" 
                            Tooltip="Like Response">
                        </ResponseToolbarItem>
                        <ResponseToolbarItem 
                            Name="save"
                            IconCss="e-icons e-save" 
                            Tooltip="Save Response">
                        </ResponseToolbarItem>
                    </ResponseToolbarItems>
                </ResponseToolbar>
            </AssistView>
        </AssistViews>
    </SfAIAssistView>
</div>

@if (!string.IsNullOrEmpty(statusMessage))
{
    <div class="alert alert-info mt-2">@statusMessage</div>
}

@code {
    private string statusMessage = "";

    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>AI generated response content that can be copied or saved.</div>";
    }

    private async Task OnToolbarItemClicked(AssistViewToolbarItemClickedEventArgs args)
    {
        var itemName = args.Name;
        
        switch (itemName)
        {
            case "copy":
                await CopyToClipboard(args);
                statusMessage = "Response copied to clipboard";
                break;
                
            case "like":
                await HandleLike(args);
                statusMessage = "Response liked";
                break;
                
            case "save":
                await HandleSave(args);
                statusMessage = "Response saved";
                break;
                
            default:
                statusMessage = $"Toolbar item clicked: {itemName}";
                break;
        }
        
        StateHasChanged();
    }

    private async Task CopyToClipboard(AssistViewToolbarItemClickedEventArgs args)
    {
        // Get response text and copy to clipboard
        var responseText = "Response text here"; // Extract from args if available
        await JS.InvokeVoidAsync("navigator.clipboard.writeText", responseText);
    }

    private async Task HandleLike(AssistViewToolbarItemClickedEventArgs args)
    {
        // Save like to database
        await Task.Delay(100);
        Console.WriteLine("Response liked");
    }

    private async Task HandleSave(AssistViewToolbarItemClickedEventArgs args)
    {
        // Save response to user's saved items
        await Task.Delay(100);
        Console.WriteLine("Response saved");
    }
}
```

## Common Patterns

### Pattern 1: Dynamic Toolbar Visibility

Show/hide toolbar items based on conditions:

```csharp
@code {
    private bool isResponseLiked = false;
    private bool isResponseSaved = false;

    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>Response content</div>";
    }
}

<SfAIAssistView PromptRequested="@OnPromptRequested">
    <AssistViews>
        <AssistView Header="AI Assistant">
            <ResponseToolbar>
                <ResponseToolbarItems>
                    <ResponseToolbarItem 
                        IconCss="e-icons e-copy" 
                        Tooltip="Copy">
                    </ResponseToolbarItem>
                    
                    <!-- Show 'Unlike' if already liked, otherwise 'Like' -->
                    <ResponseToolbarItem 
                        IconCss="@(isResponseLiked ? "e-icons e-unlike" : "e-icons e-like")" 
                        Tooltip="@(isResponseLiked ? "Unlike" : "Like")">
                    </ResponseToolbarItem>
                    
                    <!-- Only show 'Save' if not already saved -->
                    <ResponseToolbarItem 
                        IconCss="e-icons e-save" 
                        Tooltip="Save"
                        Visible="@(!isResponseSaved)">
                    </ResponseToolbarItem>
                </ResponseToolbarItems>
            </ResponseToolbar>
        </AssistView>
    </AssistViews>
</SfAIAssistView>
```

### Pattern 2: Context-Aware Toolbars

Different toolbar items based on response content:

```csharp
@code {
    private bool responseContainsCode = false;
    private bool responseContainsTable = false;

    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        
        var response = "<div><pre><code>function example() { }</code></pre></div>";
        
        responseContainsCode = response.Contains("<code>");
        responseContainsTable = response.Contains("<table>");
        
        args.Response = response;
    }
}

<SfAIAssistView PromptRequested="@OnPromptRequested">
    <AssistViews>
        <AssistView Header="AI Assistant">
            <ResponseToolbar>
                <ResponseToolbarItems>
                    <ResponseToolbarItem 
                        IconCss="e-icons e-copy" 
                        Tooltip="Copy Response">
                    </ResponseToolbarItem>
                    
                    <!-- Show 'Copy Code' only if response contains code -->
                    <ResponseToolbarItem 
                        IconCss="e-icons e-code" 
                        Tooltip="Copy Code"
                        Visible="@responseContainsCode">
                    </ResponseToolbarItem>
                    
                    <!-- Show 'Export Table' only if response contains table -->
                    <ResponseToolbarItem 
                        IconCss="e-icons e-download" 
                        Tooltip="Export Table"
                        Visible="@responseContainsTable">
                    </ResponseToolbarItem>
                </ResponseToolbarItems>
            </ResponseToolbar>
        </AssistView>
    </AssistViews>
</SfAIAssistView>
```

### Pattern 3: Rating System

Implement a rating system using toolbar items:

```csharp
@code {
    private Dictionary<int, int> responseRatings = new(); // promptIndex -> rating (1-5)

    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "<div>Response content</div>";
    }

    private async Task OnToolbarItemClicked(AssistViewToolbarItemClickedEventArgs args)
    {
        if (args.Name.StartsWith("rate"))
        {
            var rating = int.Parse(args.Name.Replace("rate", ""));
            var promptIndex = args.Item.Index; // Assuming index is available
            
            responseRatings[promptIndex] = rating;
            await SaveRating(promptIndex, rating);
            
            StateHasChanged();
        }
    }

    private async Task SaveRating(int promptIndex, int rating)
    {
        // Save to database
        await Task.Delay(100);
        Console.WriteLine($"Saved rating {rating} for prompt {promptIndex}");
    }
}

<SfAIAssistView 
    PromptRequested="@OnPromptRequested"
    ToolbarItemClicked="@OnToolbarItemClicked">
    <AssistViews>
        <AssistView Header="AI Assistant">
            <ResponseToolbar>
                <ResponseToolbarItems>
                    <ResponseToolbarItem 
                        IconCss="e-icons e-copy" 
                        Tooltip="Copy">
                    </ResponseToolbarItem>
                    
                    <!-- Rating stars -->
                    @for (int i = 1; i <= 5; i++)
                    {
                        var rating = i;
                        <ResponseToolbarItem 
                            Name="@($"rate{rating}")"
                            IconCss="e-icons e-star" 
                            Tooltip="@($"Rate {rating} stars")">
                        </ResponseToolbarItem>
                    }
                </ResponseToolbarItems>
            </ResponseToolbar>
        </AssistView>
    </AssistViews>
</SfAIAssistView>
```

### Pattern 4: Footer Toolbar with Settings

Implement settings and preferences in footer toolbar:

```csharp
@code {
    private bool showSettings = false;
    private string selectedTheme = "light";

    private void OnFooterToolbarItemClicked(AssistViewToolbarItemClickedEventArgs args)
    {
        switch (args.Name)
        {
            case "settings":
                showSettings = !showSettings;
                break;
                
            case "clear":
                ClearConversation();
                break;
                
            case "export":
                ExportConversation();
                break;
        }
        
        StateHasChanged();
    }

    private void ClearConversation()
    {
        // Clear all prompts and responses
        Console.WriteLine("Conversation cleared");
    }

    private void ExportConversation()
    {
        // Export conversation to file
        Console.WriteLine("Conversation exported");
    }
}

<div style="height: 450px;">
    <SfAIAssistView 
        PromptRequested="@OnPromptRequested"
        ToolbarItemClicked="@OnFooterToolbarItemClicked">
        <AssistViewFooterToolbar>
            <AssistViewFooterToolbarItems>
                <AssistViewFooterToolbarItem 
                    Name="settings"
                    IconCss="e-icons e-settings" 
                    Tooltip="Settings"
                    Alignment="Left">
                </AssistViewFooterToolbarItem>
                <AssistViewFooterToolbarItem 
                    Name="clear"
                    IconCss="e-icons e-trash" 
                    Tooltip="Clear Conversation"
                    Alignment="Right">
                </AssistViewFooterToolbarItem>
                <AssistViewFooterToolbarItem 
                    Name="export"
                    IconCss="e-icons e-download" 
                    Tooltip="Export Conversation"
                    Alignment="Right">
                </AssistViewFooterToolbarItem>
            </AssistViewFooterToolbarItems>
        </AssistViewFooterToolbar>
    </SfAIAssistView>
</div>

@if (showSettings)
{
    <div class="settings-panel mt-3 p-3 border rounded">
        <h5>Settings</h5>
        <div class="form-group">
            <label>Theme:</label>
            <select class="form-control" @bind="selectedTheme">
                <option value="light">Light</option>
                <option value="dark">Dark</option>
                <option value="auto">Auto</option>
            </select>
        </div>
    </div>
}
```

## Best Practices

1. **Keep toolbars minimal** - Only include essential actions (3-5 items max)
2. **Use clear icons** - Choose icons that clearly represent their action
3. **Provide tooltips** - Always include helpful tooltip text
4. **Handle errors gracefully** - Provide feedback when actions fail
5. **Consider mobile** - Ensure toolbar items are touch-friendly
6. **Use consistent naming** - Use the `Name` property for reliable event handling
7. **Disable when appropriate** - Disable items when actions aren't available
8. **Test accessibility** - Ensure keyboard navigation works properly

````
