---
name: syncfusion-blazor-form-renderer
description: Comprehensive guide to implementing, configuring, and customizing Syncfusion Blazor Form Renderer forms from schemas. Use when building or troubleshooting Blazor forms, choosing supported field widgets, configuring field UI and templates, arranging panels, tables, tabs, and cards, binding dropdown, multiselect, and checkbox-group options to remote data, configuring grid data sources, conditional data, columns, expressions, validation, remote search, sorting, filters, and paging, adding built-in or custom validation, applying conditional rules, dependent dropdowns, dynamic min/max ranges, expression-driven values, or individual and grouped form actions.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# Syncfusion Blazor Form Renderer

Use this skill when a user needs to generate, troubleshoot, or extend a schema-driven Blazor form with the Syncfusion Form Renderer component. Forms can use a JSON schema string or a C# schema object. The schema declares field definitions, layout, validation, and dynamic behavior.

## When to use this skill

Use this skill when the user needs to:

- create a Blazor app and add the Syncfusion Form Renderer package
- define a form with `properties`, `layout`, and `settings`
- add required, pattern, minLength, maxLength, or custom validation rules
- show or hide fields based on previous answers
- build dependent dropdowns or cascaded option lists
- constrain numeric/date values from another field with `minMaxRange`
- calculate values with `expressionValue` and external references
- handle submit, reset, and custom button actions
- define grouped button actions with `allowMultiple` and `buttonsGroups`
- replace built-in widgets with Razor custom templates

## Quick start

1. Add the Form Renderer package to the Blazor project:

```bash
dotnet add package Syncfusion.Blazor.FormRenderer
```

2. Import the component namespace and render the form from a JSON schema string:

```razor
@using Syncfusion.Blazor.FormRenderer

<SfFormRenderer Schema="@contactFormSchema">
    <FormRendererEvents OnSubmit="HandleSubmit" />
</SfFormRenderer>

@code {
    private readonly string contactFormSchema = """
    {
      "version": "1.0.0",
      "properties": {
        "emailAddress": {
          "id": "textbox_email",
          "name": "emailAddress",
          "type": "string",
          "label": "Email Address",
          "textboxType": "email",
          "required": true,
          "widget": "textbox"
        },
        "submit": {
          "id": "submit_button",
          "name": "defaultSubmit",
          "type": "button",
          "label": "Submit",
          "buttonType": "submit",
          "widget": "button"
        }
      },
      "layout": [
        { "type": "field", "propertyId": "emailAddress" },
        { "type": "field", "propertyId": "submit" }
      ],
      "settings": { "name": "Contact Form" }
    }
    """;

    private void HandleSubmit(FormRendererSubmitEventArgs args)
    {
        Console.WriteLine($"Valid: {args.IsValid}");
    }
}
```

For the alternative C# schema-object approach, see [references/form-schema.md](references/form-schema.md). For project setup, theme configuration, and a complete starter example, see [references/getting-started.md](references/getting-started.md).

## Documentation and navigation guide

### Getting started
Read [references/getting-started.md](references/getting-started.md)

- Blazor project setup and package installation
- CSS theme setup
- basic `Schema` + `OnSubmit` example
- run the app locally

### Form schema and field model
Read [references/form-schema.md](references/form-schema.md)

- root object structure: `version`, `properties`, `layout`, `settings`
- passing schema as JSON text or a C# schema object
- all supported field widgets, their data types, and the UI interactions they provide
- per-field presentation options and choosing widgets to match customer preferences
- layout examples for panels, tables, tabs, and cards, including how container children reference fields
- field IDs, names, labels, types, and common metadata

### Validation
Read [references/validations.md](references/validations.md)

- built-in rules like `required`, `minLength`, `maxLength`, and `pattern`
- custom validation with `customValidation` and `valid = ...`
- when validation runs on submit versus change

### Conditional behavior
Read [references/conditions.md](references/conditions.md)

- `visibleWhen`, `hideWhen`, `requiredWhen`, `readOnlyWhen`, `disabledWhen`
- rule schema, nested `and` / `or` groups, complete operator list, and each rule's effects
- component-by-component support matrix showing which condition types are supported or ignored
- `setValueWhen` and `choiceBasedField` configuration concepts

### Dynamic expressions
Read [references/expressions.md](references/expressions.md)

- `expressionValue` for derived values from other fields
- field references, array indexes, grouping, ternary syntax, and arithmetic/comparison/logical operators
- constants including `PI`, `TRUE`, `FALSE`, `NULL`, and `Math`
- aggregate, math, string, and date functions, including `DATEFORMAT`, with syntax and return types

### Dependent dropdowns
Read [references/dependent-dropdown.md](references/dependent-dropdown.md)

- cascading options with `choiceBasedField`
- `primaryFieldId` and `choiceMapping`
- `showAllWhenNotMapped` behavior for missing values

### Range logic based on other fields
Read [references/min-max-range.md](references/min-max-range.md)

- `minMaxRange` with `field` reference objects
- numeric and date range constraints driven by another field
- apply fixed `min` / `max` rules vs cross-field range rules

### Remote data binding
Read [references/remote-data-binding-in-components.md](references/remote-data-binding-in-components.md)

- remote option sources for dropdown, multiselect, and checkbox group fields
- URL adaptors, response `dataPath`, request headers, and dynamic search/filter values
- search, sort, filter, skip, and take query configuration

### Data grid features
Read [references/data-grid-features.md](references/data-grid-features.md)

- static and remote grid data sources
- column editing, validation, custom validation, and expressions
- conditional data sources driven by other form fields
- grid search, sort, filter, and paging configuration

### Form actions and templates
Read [references/form-actions.md](references/form-actions.md) and [references/templates.md](references/templates.md)

- `buttonType: 'submit'`, `'reset'`, and `'button'`, plus grouped button actions
- `FormRendererEvents` callbacks for model changes, change, submit, button clicks, and WebMCP execution
- `allowMultiple` and `buttonsGroups` item labels, actions, styles, icons, and disabled state
- Razor custom templates registered by widget type, field name, or template ID
- using `fieldData` to read field state, update values, and notify blur
- preserving the active input focus without forcing autofocus on render

## Common patterns

- Keep `name` values stable because they are used as model keys and references in expressions.
- Use `layout` objects to organize fields in panels, tables, tabs, or cards.
- When a control depends on another field, prefer `choiceBasedField` for cascading dropdown lists and `minMaxRange` for dynamic min/max limits.
- Store validation and conditional logic next to the field they affect so the schema remains easy to reason about.
- Prefer `buttonType: 'submit'` for final validation and `buttonType: 'button'` when custom action logic is required.
- Use the Blazor event declarations and template context documented in the references.

## Implementation checklist

When building or fixing a Form Renderer schema, confirm:

- every field has a unique `name` and `id`
- `layout` references valid `propertyId` values
- supported widgets match the field types
- conditional fields use valid `field` references and operators
- dynamic expressions reference existing field names with `{name}` syntax
- custom validation assigns `valid = true` or a string error message
- submit buttons are included when form submission is required
- the schema is passed as JSON text or a compatible C# schema object

This skill is intended to help generate working Blazor Form Renderer forms from the docs and component API without inventing unsupported schema properties or event names.
