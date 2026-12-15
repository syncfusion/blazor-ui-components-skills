# Templates

## Overview

Blazor templates let you replace a built-in widget with Razor content for a matching field or widget type. Register templates as child content of `SfFormRenderer` with `FormRendererCustomWidgetSettings` and `FormRendererCustomWidgetSetting`.

## Custom widget setting API

Each `FormRendererCustomWidgetSetting` can select matching fields with one of these parameters:

| Parameter | Purpose |
| --- | --- |
| `Type` | Match the schema widget type, such as `dropdown` or `textbox`. |
| `TemplateID` | Match the field's schema `templateId`. |
| `FieldName` | Match the field's schema `name`. |
| `Context` | Names the template context variable, commonly `fieldData`. |

Place settings inside `FormRendererCustomWidgetSettings`, itself nested inside `SfFormRenderer`. Use the selector that matches the requested scope: `Type` for every field of a widget type, `FieldName` for one field, or `TemplateID` for fields marked in the schema. Prefer one selector per setting rather than relying on precedence when selectors overlap.

## Input template contract

When a template replaces an editable field, read its current value from `fieldData.ValueAsString` or the correctly typed `fieldData.Value`. Send edits back through `fieldData.SetValueAsync`, `SetStringValueAsync`, or the matching typed setter so the renderer can update state, run validation, and recalculate dependent values. Call `fieldData.NotifyBlurAsync()` when the custom control loses focus.

Keep the actual interactive control keyboard-focusable and connected to renderer state. Preserve its focus during value updates, and do not force autofocus on render unless the user explicitly requests initial focus. Use `Required`, `Disabled`, `ReadOnly`, `HasError`, and `AriaDescribedBy` from `fieldData` to preserve field behavior and accessibility.

## Register a Blazor template for a widget type

Use `TemplateID` for a field-specific template or `Type` to replace every field using a widget. The schema can set `templateId` on a field when the template is targeted that way:

```json
{
  "email": {
    "id": "email",
    "name": "email",
    "type": "string",
    "widget": "textbox",
    "templateId": "emailTemplate"
  }
}
```

Register the Razor template inside the renderer. The text input below reads and updates its field through `fieldData`; the dropdown demonstrates a type-based template:

```razor
<SfFormRenderer Schema="@contactFormSchema">
    <FormRendererCustomWidgetSettings>
        <FormRendererCustomWidgetSetting TemplateID="emailTemplate" Context="fieldData">
            <input id="@fieldData.Id"
                   class="e-input custom-input"
                   name="@fieldData.Name"
                   type="@(fieldData.AdditionalProperties["TextBoxType"]?.ToString() ?? "email")"
                   value="@fieldData.ValueAsString"
                   placeholder="@(fieldData.AdditionalProperties["Placeholder"]?.ToString())"
                   required="@fieldData.Required"
                   disabled="@fieldData.Disabled"
                   aria-invalid="@fieldData.HasError"
                   aria-describedby="@fieldData.AriaDescribedBy"
                   @onchange="args => fieldData.SetValueAsync(args.Value)"
                   @onblur="() => fieldData.NotifyBlurAsync()" />
        </FormRendererCustomWidgetSetting>
        <FormRendererCustomWidgetSetting Type="dropdown" Context="fieldData">
            <select id="@fieldData.Id"
                    name="@fieldData.Name"
                    value="@fieldData.ValueAsString"
                    required="@fieldData.Required"
                    disabled="@(fieldData.Disabled || fieldData.ReadOnly)"
                    aria-invalid="@fieldData.HasError"
                    aria-describedby="@fieldData.AriaDescribedBy"
                    @onchange="args => fieldData.SetValueAsync(args.Value)"
                    @onblur="() => fieldData.NotifyBlurAsync()">
                @foreach (var option in fieldData.AdditionalProperties["Options"] as IEnumerable<object> ?? Array.Empty<object>())
                {
                    var optionText = option?.ToString() ?? string.Empty;
                    var optionValue = optionText;
                    if (option is System.Text.Json.JsonElement jsonOption &&
                        jsonOption.ValueKind == System.Text.Json.JsonValueKind.Object)
                    {
                        optionText = jsonOption.TryGetProperty("text", out var text) ? text.ToString() : optionText;
                        optionValue = jsonOption.TryGetProperty("value", out var value) ? value.ToString() : optionText;
                    }
                    <option value="@optionValue">@optionText</option>
                }
            </select>
        </FormRendererCustomWidgetSetting>
    </FormRendererCustomWidgetSettings>
</SfFormRenderer>
```

The schema's `templateId` must match the Razor setting's `TemplateID`. A `Type` selector matches the field's `widget`.

## Apply a template to a single field

Inside `FormRendererCustomWidgetSettings`, use `FieldName` to select a field by its schema `name`, or `TemplateID` to select fields carrying that schema value:

```razor
<FormRendererCustomWidgetSettings>
    <FormRendererCustomWidgetSetting FieldName="email" Context="fieldData">
        <input id="@fieldData.Id"
               value="@fieldData.ValueAsString"
               @onchange="args => fieldData.SetValueAsync(args.Value)" />
    </FormRendererCustomWidgetSetting>
    <FormRendererCustomWidgetSetting TemplateID="passwordTemplate" Context="fieldData">
        @fieldData.Label
    </FormRendererCustomWidgetSetting>
</FormRendererCustomWidgetSettings>
```

`FieldName` matches the field's schema `name`; `TemplateID` matches its schema `templateId`. Keep each setting's selector aligned with the field declaration.

## Updating the form value from a custom template

For native elements, use `SetValueAsync` on change and notify the renderer when the control blurs:

```razor
<input value="@fieldData.ValueAsString"
       @onchange="args => fieldData.SetValueAsync(args.Value)"
       @onblur="() => fieldData.NotifyBlurAsync()" />
```

For other control types, use their documented value and change APIs and the matching `fieldData` setter. Do not assume every control uses the same event or value type.

## Key guidance

Use custom templates when the built-in widget does not match the requested UI. Keep the custom control's value synchronized through `fieldData`, preserve built-in required/disabled/read-only and validation states, and use Blazor/Razor syntax.
