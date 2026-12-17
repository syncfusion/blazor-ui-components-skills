# Conversation History

## Table of Contents
- [Enable the History Panel](#enable-the-history-panel)
- [Bind Saved Conversations](#bind-saved-conversations)
- [AssistViewConversation Properties](#assistviewconversation-properties)
- [Active Conversation](#active-conversation)
- [History Events](#history-events)
- [AssistViewConversationEventArgs Properties](#assistviewconversationeventargs-properties)
- [Selecting a Conversation from Code](#selecting-a-conversation-from-code)
- [Deleting All Conversations](#deleting-all-conversations)
- [Conversation Branching](#conversation-branching)
- [Persistence Example](#persistence-example)
- [Best Practices](#best-practices)

## Overview

The AI AssistView keeps a list of saved conversations and can show them in a history panel. Users start new conversations, switch between them, and rename, pin, archive or delete them. The application owns the stored data, so conversations can be loaded from and saved to any store.

## Enable the History Panel

`ShowConversationHistory` shows or hides the history panel. The default is `false`. Hiding the panel does not remove the conversations from `ConversationHistory`.

```csharp
<SfAIAssistView ShowConversationHistory="true"
                ConversationHistory="@conversations"
                PromptRequested="@OnPromptRequested">
</SfAIAssistView>
```

## Bind Saved Conversations

`ConversationHistory` is a `List<AssistViewConversation>`. The component updates the active item as prompts and responses are added. Temporary conversations are not added to this collection.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 450px; width: 750px;">
    <SfAIAssistView ShowConversationHistory="true"
                    ConversationHistory="@conversations"
                    @bind-ActiveConversationId="@activeConversationId"
                    PromptRequested="@PromptRequest">
    </SfAIAssistView>
</div>

@code {
    private string activeConversationId = "chat-1";
    private List<AssistViewConversation> conversations = new List<AssistViewConversation>()
    {
        new AssistViewConversation()
        {
            Id = "chat-1",
            Title = "What is AI?",
            Time = DateTime.UtcNow.AddHours(-2).ToString("O"),
            Prompts = new List<AssistViewPrompt>()
            {
                new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence." }
            }
        },
        new AssistViewConversation()
        {
            Id = "chat-2",
            Title = "Release notes",
            Time = DateTime.UtcNow.AddDays(-1).ToString("O"),
            IsPinned = true,
            Prompts = new List<AssistViewPrompt>()
            {
                new AssistViewPrompt() { Prompt = "Summarize the release notes.", Response = "The release adds conversation history, citations, quoting and feedback." }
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

## AssistViewConversation Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `string` | Unique identifier of the conversation. |
| `Title` | `string` | Title shown in the history panel. |
| `Time` | `string` | Last activity time in ISO 8601 format (for example `DateTime.UtcNow.ToString("O")`). |
| `IsPinned` | `bool` | Pins the conversation in the history panel. Default is `false`. |
| `IsArchived` | `bool` | Marks the conversation as archived. Archived conversations stay in the collection and can be restored. Default is `false`. |
| `Prompts` | `List<AssistViewPrompt>` | Prompts and responses on the active path of the conversation. |

## Active Conversation

`ActiveConversationId` (`string`, default empty) is the `Id` of the open conversation. It is empty when no saved conversation is active. It supports two-way binding through `ActiveConversationIdChanged`, which is raised after a conversation is created, selected or cleared.

> Changing `ActiveConversationId` in code does not open a conversation. Use `SelectConversationAsync` to open one.

## History Events

| Event | Raised when |
|-------|-------------|
| `ConversationChanged` | A conversation is created, selected, renamed, pinned, archived or deleted. `Action` holds `created`, `selected`, `renamed`, `pinned`, `archived` or `deleted`. |
| `ConversationSave` | A conversation is ready to be stored: after each prompt and response, and after a rename, pin, archive or undo of a delete. `Conversation` holds the data to store. |
| `ConversationsCleared` | Every conversation is deleted. No arguments are passed. |
| `ConversationForked` | A conversation is branched into a new conversation. |

The history actions in the panel are: **New conversation** (raises `created`), **Select** (opens a saved conversation, saving the current one first; raises `selected`), **Rename, pin, archive and delete** (update the `ConversationHistory` collection), and **Delete all**.

### Archiving conversations

Archiving hides a conversation from the main list and moves it into an **Archived** group at the bottom of the panel. The group is collapsed by default and its header shows the count (for example `Archived · 2`); selecting the header expands or collapses it. Archived conversations stay in `ConversationHistory`, so they can be restored.

- Archiving sets `IsArchived` to `true` on the conversation and raises `ConversationChanged` with `Action` = `archived` and `IsArchived` set. `ConversationSave` is raised right after, so the store can persist the change.
- Archiving the active conversation starts a new conversation, so the archived one is no longer active.
- Restoring a conversation sets `IsArchived` back to `false` (through the same action) and moves it back to the main list.
- Deleting the active conversation selects the next conversation that is not archived.

```csharp
private async Task OnConversationChanged(AssistViewConversationEventArgs args)
{
    if (args.Action == "archived")
    {
        // args.IsArchived is true when archived, false when restored
    }
}
```

```csharp
<SfAIAssistView ShowConversationHistory="true"
                ConversationHistory="@conversations"
                ConversationChanged="@OnConversationChanged"
                ConversationSave="@OnConversationSave"
                ConversationsCleared="@OnConversationsCleared"
                PromptRequested="@OnPromptRequested">
</SfAIAssistView>

@code {
    private void OnConversationChanged(AssistViewConversationEventArgs args)
    {
        // args.Action: created, selected, renamed, pinned, archived or deleted
    }

    private void OnConversationSave(AssistViewConversationEventArgs args)
    {
        // args.Conversation holds the data to store
    }

    private void OnConversationsCleared()
    {
    }
}
```

## AssistViewConversationEventArgs Properties

Each history event receives an `AssistViewConversationEventArgs`.

| Property | Type | Description |
|----------|------|-------------|
| `Action` | `string?` | The history action. Not set for `ConversationSave` and `ConversationForked`. |
| `Conversation` | `AssistViewConversation?` | The conversation to persist. Set for `ConversationSave`. |
| `ConversationId` | `string` | Identifier of the conversation related to the event. |
| `Title` | `string` | Title of the conversation. |
| `IsPinned` | `bool?` | Pinned state. Set when `Action` is `pinned`. |
| `IsArchived` | `bool?` | Archived state. Set when `Action` is `archived`. |
| `SourceConversationId` | `string?` | Identifier of the branched conversation. Set for `ConversationForked`. |
| `MessageId` | `string?` | Identifier of the message where the branch ends. Set for `ConversationForked`. |

## Selecting a Conversation from Code

`SelectConversationAsync(string id)` opens a saved conversation by its `Id`. An unknown or already active identifier is ignored. The method saves the current conversation and raises `ConversationChanged` with the action `selected`.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<button @onclick="OpenReleaseNotes">Open "Release notes"</button>

<SfAIAssistView @ref="assistView"
                ShowConversationHistory="true"
                ConversationHistory="@conversations"
                PromptRequested="@PromptRequest">
</SfAIAssistView>

@code {
    private SfAIAssistView? assistView;
    private List<AssistViewConversation> conversations = new List<AssistViewConversation>();

    private async Task OpenReleaseNotes()
    {
        await assistView!.SelectConversationAsync("chat-2");
    }

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply.";
    }
}
```

## Deleting All Conversations

`DeleteAllConversationsAsync()` removes every saved conversation. It raises `ConversationsCleared` and then starts a new empty conversation. Clearing the `ConversationHistory` collection directly does not raise this event.

```csharp
private async Task DeleteAll()
{
    await assistView!.DeleteAllConversationsAsync();
}
```

## Conversation Branching

`AllowConversationBranching` (default `true`) lets users create a new conversation from a message. A branch action appears beneath a completed assistant response. Choosing it creates a new conversation with the active path through that message and raises `ConversationForked`. When the property is `false`, the branching UI is hidden and `ConversationForked` is not raised.

| Method | Description |
|--------|-------------|
| `ForkConversationAsync(string? messageId = null)` | Creates a new conversation up to the given message identifier, or up to the latest message. Returns the new conversation `Id`, or `null` when the branch cannot be created (for example while a response is streaming). |
| `GetBranches()` | Returns the selectable response branches of the active conversation as `List<AssistViewBranchInfo>`. Empty when there are no prompts. |
| `OpenBranchListAsync(string? messageId = null)` | Opens the branch picker for the given message identifier, or the latest message. |

`AssistViewBranchInfo` has `LastPromptId`, `Prompt`, `Preview`, `Length`, `UpdatedAt` and `Active` properties.

```csharp
private async Task Fork()
{
    string? newId = await assistView!.ForkConversationAsync();
    message = newId == null ? "The branch cannot be created." : $"New conversation: {newId}";
}
```

## Export and Temporary Chat

- `AllowConversationExport` (default `true`) shows or hides the export menu in the header. When `false`, the export action is hidden and saved conversations are not changed.
- `AllowTemporaryChat` (default `true`) controls whether a temporary conversation can be started from the header. Temporary conversations are not added to `ConversationHistory`.

## Persistence Example

Store each conversation in `ConversationSave`, and load the saved list into `ConversationHistory` at startup. This example uses an in-memory store; replace it with your database or API.

```csharp
@using Syncfusion.Blazor.InteractiveChat

<SfAIAssistView ShowConversationHistory="true"
                ConversationHistory="@conversations"
                ConversationSave="@OnConversationSave"
                ConversationsCleared="@OnConversationsCleared"
                PromptRequested="@OnPromptRequested">
</SfAIAssistView>

@code {
    private static readonly Dictionary<string, AssistViewConversation> store = new();
    private List<AssistViewConversation> conversations = new();

    protected override void OnInitialized()
    {
        conversations = store.Values.ToList();
    }

    private void OnConversationSave(AssistViewConversationEventArgs args)
    {
        if (args.Conversation != null)
        {
            store[args.Conversation.Id] = args.Conversation;
        }
    }

    private void OnConversationsCleared()
    {
        store.Clear();
    }

    private async Task OnPromptRequested(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply.";
    }
}
```

## Best Practices

1. **Persist on `ConversationSave`** - it fires after every prompt, response, rename, pin and archive, so the store stays current.
2. **Use `SelectConversationAsync` to open a conversation** - setting `ActiveConversationId` in code only changes the id.
3. **Use `DeleteAllConversationsAsync`** - clearing `ConversationHistory` directly does not raise `ConversationsCleared`, so the store is not updated.
4. **Keep `Time` in ISO 8601** - use `ToString("O")`.
