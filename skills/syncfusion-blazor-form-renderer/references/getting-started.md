# Getting Started with Blazor Form Renderer

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Create a Blazor project](#create-a-blazor-project)
- [Install the packages](#install-the-packages)
- [Import the theme](#import-the-theme)
- [Add the Form Renderer](#add-the-form-renderer)
- [Run the app](#run-the-app)

## Overview

The Blazor Form Renderer builds forms from a schema. The schema declares fields, layout, and behavior; render it with `SfFormRenderer` from `Syncfusion.Blazor.FormRenderer`.

The component accepts the schema in either of these forms:

- a JSON string stored in a C# field or property
- a C# schema object whose properties map to the schema names

Both approaches render the same schema structure. See [Form Schema](form-schema.md) for examples and the differences.

## Prerequisites

- Install a supported .NET SDK and create or use an ASP.NET Core Blazor app.
- Check the Syncfusion Blazor system requirements and package compatibility for the project's target framework.

## Create a Blazor project

Create a Blazor Web App:

```bash
dotnet new blazor -o MyFormApp
cd MyFormApp
```

## Install the packages

Add the Form Renderer and theme packages:

```bash
dotnet add package Syncfusion.Blazor.FormRenderer
dotnet add package Syncfusion.Blazor.Themes
```

## Import the theme

Add a Syncfusion theme stylesheet to the app's host document. For example, in `Components/App.razor`:

```html
<link rel="stylesheet" href="_content/Syncfusion.Blazor.Themes/fluent2.css" />
```

The theme package exposes several themes; select the one that matches the application. The Form Renderer package also uses the Syncfusion Blazor script. Add it to the app host document before the Blazor script:

```html
<script src="_content/Syncfusion.Blazor.Core/scripts/syncfusion-blazor.min.js"></script>
```

## Add the Form Renderer

In a Razor component, import the component namespace, pass a JSON schema string to `Schema`, and subscribe to the submit event through `FormRendererEvents`:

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
        Console.WriteLine(args.Data);
        Console.WriteLine($"Valid: {args.IsValid}");
    }
}
```

To pass a C# schema object instead, bind that object to `Schema` the same way. Use schema model classes with `JsonPropertyName` mappings for the JSON property names; see [Form Schema](form-schema.md).

## Run the app

Run the Blazor app:

```bash
dotnet run
```

Open the local URL reported by the .NET CLI to view the form.
