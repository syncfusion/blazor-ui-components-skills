# Form Actions

## Table of Contents
- [Overview](#overview)
- [Button types](#button-types)
- [Submit button](#submit-button)
- [Reset button](#reset-button)
- [Custom button action](#custom-button-action)
- [Button group](#button-group)
- [Detecting field changes](#detecting-field-changes)
- [Available Blazor events](#available-blazor-events)
- [Key guidance](#key-guidance)

## Overview

Forms often include action buttons. The Form Renderer follows the schema pattern for actions as well: each button is a field in `properties` with a `buttonType`. In Blazor, declare component callbacks with `FormRendererEvents` inside `SfFormRenderer`.

## Button types

| `buttonType` | Behavior | Blazor callback |
| --- | --- | --- |
| `submit` | validates and submits the form | `OnSubmit` |
| `reset` | restores the form to its initial state | no event |
| `button` | runs custom logic | `OnButtonClick` |

## Submit button

```json
{
  "submit": {
    "id": "submit_button_initial",
    "name": "defaultFormsubmit",
    "type": "button",
    "label": "Submit",
    "buttonType": "submit",
    "widget": "button",
    "style": "primary"
  }
}
```

When the form is submitted, `OnSubmit` receives `FormRendererSubmitEventArgs`, including `Data` and `IsValid`.

## Reset button

```json
{
  "reset": {
    "id": "reset_button_initial",
    "name": "defaultFormreset",
    "type": "button",
    "label": "Reset",
    "buttonType": "reset",
    "widget": "button",
    "style": "primary"
  }
}
```

The reset button restores the form to its initial values through the renderer's reset behavior.

## Custom button action

Use a plain button for custom business logic and handle its click through `FormRendererEvents.OnButtonClick`:

```json
{
  "cancel": {
    "id": "cancel_button_initial",
    "name": "defaultFormcancel",
    "type": "button",
    "label": "Cancel",
    "buttonType": "button",
    "widget": "button",
    "style": "secondary"
  }
}
```

```razor
<SfFormRenderer Schema="@contactFormSchema">
    <FormRendererEvents OnButtonClick="HandleButtonClick" />
</SfFormRenderer>

@code {
    private void HandleButtonClick(FormRendererButtonClickEventArgs args)
    {
        Console.WriteLine($"Clicked {args.Id}: {args.Label}");
    }
}
```

## Button group

To render multiple button actions together, define a button field with `allowMultiple` and a `buttonsGroups` array. Each item can set its own action `type`, `label`, `style`, `iconCss`, `iconPosition`, and `disabled` state.

```json
{
  "version": "0.1.0",
  "properties": {
    "button": {
      "id": "button_1790832556007_795",
      "name": "button_270",
      "type": "button",
      "label": "Button",
      "buttonType": "button",
      "widget": "button",
      "allowMultiple": true,
      "style": "primary",
      "buttonsGroups": [
        {
          "label": "Submit",
          "type": "submit",
          "style": "success",
          "iconCss": "e-icons e-check",
          "iconPosition": "Right",
          "disabled": false
        },
        {
          "label": "Reset",
          "type": "reset",
          "style": "error",
          "iconCss": "e-icons e-close",
          "iconPosition": "Right",
          "disabled": false
        },
        {
          "label": "Action",
          "type": "button",
          "style": "information",
          "iconCss": "",
          "iconPosition": "Left",
          "disabled": false
        }
      ]
    },
    "submit": {
      "id": "default-submit-button",
      "name": "defaultSubmit",
      "type": "button",
      "label": "Submit",
      "buttonType": "submit",
      "widget": "button"
    }
  },
  "layout": [
    { "type": "field", "propertyId": "button" },
    { "type": "field", "propertyId": "submit" }
  ],
  "settings": {
    "name": "Untitled Form"
  }
}
```

Include the group field in `layout` as usual. In this example, the group contains submit, reset, and plain button actions; the separate submit field is also included in the form layout.

## Detecting field changes

The `OnChange` event fires when a field value changes. `FormRendererChangeEventArgs` provides the changed field identifier and its value:

| Member | Description |
| --- | --- |
| `Field` | The changed field identifier. |
| `Value` | The new field value. |

```razor
<SfFormRenderer Schema="@contactFormSchema">
    <FormRendererEvents OnChange="HandleChange" />
</SfFormRenderer>

@code {
    private void HandleChange(FormRendererChangeEventArgs args)
    {
        Console.WriteLine($"{args.Field}: {args.Value}");
    }
}
```

The renderer updates form state and reevaluates dependent expressions, conditions, and validation as values change. Buttons use submit or button-click behavior according to their action type; reset does not raise an event.

## Available Blazor events

`FormRendererEvents` exposes these Blazor callbacks:

| Callback | Purpose |
| --- | --- |
| `ModelChanged` | Raised after the form model changes; also supports Blazor's `@bind-Model` convention. |
| `OnChange` | Raised after a field value changes. |
| `OnSubmit` | Raised when the form is submitted. |
| `OnButtonClick` | Raised when a form button is clicked. |
| `OnWebMcpExecute` | Raised before a built-in WebMCP tool executes. |

Declare callbacks as attributes on the nested `FormRendererEvents` component. Use the event names and argument types exposed by the installed Blazor package.

## Key guidance

Use individual button fields for standalone actions or `buttonsGroups` when related actions should be presented together. Use `submit` for final validation, `reset` for restoring initial values, and `button` for custom behavior such as navigation or API requests. Keep action fields in the `layout` array so they render in the form.
