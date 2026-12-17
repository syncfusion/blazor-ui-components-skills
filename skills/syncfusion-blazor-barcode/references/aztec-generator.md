# Aztec Generator Reference

## Contents

- Symbol forms
- Layers
- Error correction percentage
- Combining the settings
- Dimensions
- Colors
- Module width with XDimension
- Margin around the symbol
- Display text
- Text margin
- Validation events
- Exporting the symbol as an image
- Updating the barcode from UI controls

## Symbol Forms

The `SymbolForm` property selects the Aztec format. It takes a value of the `AztecSymbolForm` enum.

| Value | Format | Layers | Bulls-eye finder |
| --- | --- | --- | --- |
| `AztecSymbolForm.Auto` | Smallest form that holds the data | Depends on data | Either |
| `AztecSymbolForm.Compact` | Compact Aztec | 1 to 4 | 2 rings |
| `AztecSymbolForm.FullRange` | Full-range Aztec | 1 to 32 | 3 rings |

The docs do not state the default form. Set `SymbolForm` explicitly so the symbol does not change with the data.

`Auto` checks whether the data fits a Compact symbol. When the data is larger than Compact capacity, the component switches to a Full-range symbol. Use `Auto` unless the layout has a fixed symbol form requirement.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px" Height="200px" Value="EVENT-TICKET-7890" SymbolForm="AztecSymbolForm.Auto"></SfAztecGenerator>
<SfAztecGenerator Width="200px" Height="200px" Value="COMPACT-DATA-001" SymbolForm="AztecSymbolForm.Compact"></SfAztecGenerator>
<SfAztecGenerator Width="250px" Height="250px" Value="FULLRANGE-LARGE-PAYLOAD-DATA-STRING-2026" SymbolForm="AztecSymbolForm.FullRange"></SfAztecGenerator>
```

Use `Compact` when the space is strictly limited and the payload is short. Use `FullRange` when the payload is large or the symbol needs more layers.

## Layers

The `Layers` property sets the number of concentric data rings around the central finder pattern.

- `Layers="0"` tells the component to find the smallest layer count that holds the data and the error correction codewords. This is the automatic mode.
- A Compact symbol accepts 1 to 4 layers.
- A Full-range symbol accepts 1 to 32 layers.
- More layers mean a larger symbol and more capacity.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px" Height="200px" Value="AZTEC-DATA" Layers="0"></SfAztecGenerator>
<SfAztecGenerator Width="200px" Height="200px" Value="AZTEC-DATA" SymbolForm="AztecSymbolForm.Compact" Layers="2"></SfAztecGenerator>
<SfAztecGenerator Width="250px" Height="250px" Value="AZTEC-FULLRANGE-DATA" SymbolForm="AztecSymbolForm.FullRange" Layers="8"></SfAztecGenerator>
```

### Layer limits

- A `Layers` value above 4 with `Compact` fails validation.
- A `Layers` value above 32 with `FullRange` fails validation.
- A fixed layer count that cannot hold the data plus the error correction fails validation.

Prefer `Layers="0"` unless a specific symbol size is required. A fixed count is a hard requirement. The component does not change it to make the data fit.

## Error Correction Percentage

The `ErrorCorrectionPercentage` property sets the share of symbol capacity that holds Reed-Solomon error correction codewords. Valid values run from 5 to 95. The default is 23.

Higher values let the symbol survive more damage, but they leave less room for user data. The symbol may also grow.

| Percentage | Data capacity | Damage resistance | Typical use |
| --- | --- | --- | --- |
| 5 to 15 | Maximum | Minimum | Clean electronic displays and pristine labels |
| 23 (default) | High | Balanced | Standard industrial, transit, and ticketing use |
| 25 to 50 | Moderate | High | Printed boarding passes, wristbands, exposed labels |
| 51 to 95 | Minimum | Maximum | Harsh environments with a high risk of surface damage |

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px" Height="200px" Value="AZTEC-TICKET-2026"></SfAztecGenerator>
<SfAztecGenerator Width="200px" Height="200px" Value="AZTEC-HIGH-CAPACITY-DATA" ErrorCorrectionPercentage="10"></SfAztecGenerator>
<SfAztecGenerator Width="200px" Height="200px" Value="AZTEC-TICKET-2026" ErrorCorrectionPercentage="50"></SfAztecGenerator>
```

## Combining the Settings

Work through these steps when a symbol fails to appear:

1. Check that `Value` is not empty and fits the chosen form. `Compact` holds less than `FullRange`.
2. Check that `Layers` is `0`, or within the range of the chosen form.
3. Lower `ErrorCorrectionPercentage` if the data is close to the capacity limit.
4. Enlarge `Width` and `Height`, or lower `XDimension`, if the symbol does not fit the component.
5. Handle `OnValidationFailed` to read the message. See [Validation Events](#validation-events).

### Gotchas

- `Auto` can change the symbol size when the data changes. Fix the form and layers when a constant size matters, such as on a printed template.
- Error correction and capacity pull against each other. Raising the percentage on a large payload can make the symbol fail even though the default works.

## Dimensions

`Width` and `Height` set the size of the component. Both take a string with a unit, such as `px`, `%`, or `em`. Both default to `100%`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="250px" Height="250px" Value="AZTEC-TICKET-2026"></SfAztecGenerator>
```

The symbol is drawn inside the component. If the symbol and the display text do not fit, the barcode is not drawn. Increase the size or reduce `XDimension`.

## Colors

- `ForeColor` sets the dark modules and the display text. The default is `black`.
- `BackgroundColor` sets the light modules. The default is `white`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px" Height="200px" ForeColor="darkblue" Value="BP-2026-000123"></SfAztecGenerator>
<SfAztecGenerator Width="200px" Height="200px" BackgroundColor="lightyellow" ForeColor="darkblue" Value="PATIENT-45821"></SfAztecGenerator>
```

Keep the contrast high. Dark modules on a pale background scan best. Light modules on a dark background often fail on scanners that expect dark bars on light.

## Module Width with XDimension

`XDimension` sets the pixel width of one square module.

- `0` (default) fits the symbol to the space given by `Width` and `Height`. The component picks the module size.
- A value greater than `0` fixes the module size. Larger values make the symbol bigger. If the symbol does not fit, the barcode is not drawn and `OnValidationFailed` fires.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px" Height="200px" Value="AZTEC-TICKET-2026" XDimension="0"></SfAztecGenerator>
<SfAztecGenerator Width="250px" Height="250px" Value="AZTEC-TICKET-2026" XDimension="4"></SfAztecGenerator>
```

Use a fixed `XDimension` when the printed size must match across outputs. Use `0` when the symbol should fill whatever space the layout gives it.

## Margin Around the Symbol

The `Margin` value is an `AztecMargin` child element. It sets the space between the component edge and the symbol. Each side accepts a number of pixels. The default for each side is `10`.

| Property | Meaning | Default |
| --- | --- | --- |
| `Left` | Space from the left side | 10 |
| `Right` | Space from the right side | 10 |
| `Top` | Space from the top side | 10 |
| `Bottom` | Space from the bottom side | 10 |

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="250px" Height="250px" Value="EVENT-TICKET-7890">
    <AztecMargin Left="20" Top="20" Right="20" Bottom="20"></AztecMargin>
</SfAztecGenerator>
```

Aztec codes need little quiet zone, so a small margin is usually enough. Use a larger margin only when the layout requires space around the code.

## Display Text

The `AztecGeneratorDisplayText` child element adds a caption to the symbol. Place it inside `SfAztecGenerator`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px" Height="200px" Value="SYNCFUSION123">
    <AztecGeneratorDisplayText Text="Ticket ID: 000123"></AztecGeneratorDisplayText>
</SfAztecGenerator>
```

| Property | Meaning | Default |
| --- | --- | --- |
| `Text` | Caption text | empty string |
| `FontFamily` | Font of the caption | `monospace` |
| `FontSize` | Size in pixels | `20` |
| `Position` | `Top` or `Bottom` of the symbol (`TextPosition.Top`) | `Bottom` |
| `Alignment` | `Left`, `Center`, or `Right` (`Alignment.Left`) | `Center` |
| `Visibility` | `true` shows the text, `false` hides it | `true` |
| `Margin` | `AztecTextMargin` space between the text and the symbol | `0` on each side |

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px" Height="200px" Value="support@syncfusion.com">
    <AztecGeneratorDisplayText Text="Ticket ID: 000123" FontFamily="Arial" FontSize="16" Position="TextPosition.Top" Alignment="Alignment.Left"></AztecGeneratorDisplayText>
</SfAztecGenerator>
```

To hide the caption without removing the element, set `Visibility="false"`:

```cshtml
<SfAztecGenerator Width="200px" Height="200px" Value="support@syncfusion.com">
    <AztecGeneratorDisplayText Visibility="false"></AztecGeneratorDisplayText>
</SfAztecGenerator>
```

### Text Margin

`AztecTextMargin` adds space between the caption and the symbol. Its four sides default to `0`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="250px" Height="250px" Value="BP-2026-000123">
    <AztecGeneratorDisplayText Text="Ticket ID: 000123">
        <AztecTextMargin Left="5" Top="10" Right="5" Bottom="10"></AztecTextMargin>
    </AztecGeneratorDisplayText>
</SfAztecGenerator>
```

### Gotchas

- A long caption that is wider than the component can be clipped. Give the component more width or use a shorter `Text`.
- Pick the caption's `FontSize` so that the symbol still fits. The caption takes room from the symbol area.

## Validation Events

The `OnValidationFailed` event fires when the component cannot produce a valid Aztec symbol. The handler receives a `ValidationFailedEventArgs` value. Read its `Message` to find the cause.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfAztecGenerator Width="200px"
                  Height="200px"
                  Value="AZTEC-DATA"
                  OnValidationFailed="@OnValidationFailed">
</SfAztecGenerator>

@code
{
    public void OnValidationFailed(ValidationFailedEventArgs args)
    {
        Console.WriteLine($"Aztec validation failed: {args.Message}");
    }
}
```

### Causes

- **Capacity overflow.** The data is larger than the chosen symbol form or layer count can hold.
- **Layer out of range.** `Layers` is above 4 with `Compact`, or above 32 with `FullRange`.
- **Conflicting settings.** The data length, the error correction percentage, and the form or layers cannot combine into a valid code.
- **Size does not fit.** A fixed `XDimension` makes the symbol bigger than `Width` and `Height`.

### Handling the Event

- Log the message and show a plain message to the user, such as "The data is too long for this label."
- Fix the cause in code, for example by switching `SymbolForm` to `FullRange`, lowering `ErrorCorrectionPercentage`, or setting `Layers` to `0`.
- Do not assume a barcode is drawn after a failure. The docs say an invalid symbol is not rendered.

## Exporting the Symbol as an Image

The `Export` method saves the symbol as a file in the browser. Its arguments are the file name and a `BarcodeExportType` value. The supported types are `JPG` and `PNG`.

Capture the component with `@ref` and call `Export` on that reference:

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<input type="button" value="Export JPG" @onclick="@OnExport" />

<SfAztecGenerator Width="200px" Height="200px" Value="SYNCFUSION123" @ref="@AztecBarcode">
    <AztecGeneratorDisplayText Text="Ticket ID: 000123"></AztecGeneratorDisplayText>
</SfAztecGenerator>

@code
{
    private SfAztecGenerator AztecBarcode;

    private void OnExport()
    {
        AztecBarcode.Export("AztecCode", BarcodeExportType.JPG);
    }
}
```

Use `BarcodeExportType.PNG` instead when the image needs a transparent or lossless format. Pass the file name without an extension, as the example does.

## Updating the Barcode from UI Controls

The component redraws whenever a bound property changes. Bind the properties to Blazor state. The example below uses Syncfusion input controls to edit the value, colors, size, symbol form, layers, error correction, module width, and caption.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator
@using Syncfusion.Blazor.Inputs
@using Syncfusion.Blazor.DropDowns

<div style="margin: 20px;">
    <div style="margin-bottom: 10px;">
        <label>Aztec Value: </label>
        <SfTextBox @bind-Value="@AztecValue" Placeholder="Enter data or ticket value"></SfTextBox>
    </div>

    <div style="margin-bottom: 10px;">
        <label>Foreground Color: </label>
        <input type="color" @bind="@ForeColor" />
    </div>

    <div style="margin-bottom: 10px;">
        <label>Background Color: </label>
        <input type="color" @bind="@BackgroundColor" />
    </div>

    <div style="margin-bottom: 10px;">
        <label>Barcode Size: </label>
        <SfSlider @bind-Value="@BarcodeSize" Min="150" Max="400" Step="10"></SfSlider>
        <span>@BarcodeSize px</span>
    </div>

    <div style="margin-bottom: 10px;">
        <label>Symbol Form: </label>
        <SfDropDownList TValue="AztecSymbolForm" TItem="AztecSymbolForm" DataSource="@SymbolForms" @bind-Value="@SelectedSymbolForm">
            <DropDownListFieldSettings Text="ToString" Value="ToString"></DropDownListFieldSettings>
        </SfDropDownList>
    </div>

    <div style="margin-bottom: 10px;">
        <label>Layers (0 = Auto): </label>
        <SfNumericTextBox @bind-Value="@Layers" Min="0" Max="32" Step="1"></SfNumericTextBox>
    </div>

    <div style="margin-bottom: 10px;">
        <label>Error Correction Percentage (5-95%): </label>
        <SfNumericTextBox @bind-Value="@ErrorCorrectionPercentage" Min="5" Max="95" Step="5"></SfNumericTextBox>
    </div>

    <div style="margin-bottom: 10px;">
        <label>XDimension: </label>
        <SfNumericTextBox @bind-Value="@XDimension" Min="0" Max="10" Step="1"></SfNumericTextBox>
    </div>

    <div style="margin-bottom: 10px;">
        <label>Display Text: </label>
        <SfTextBox @bind-Value="@DisplayTextValue" Placeholder="Enter display text"></SfTextBox>
    </div>
</div>

<div style="margin-top: 30px; padding: 20px; border: 1px solid #ccc; text-align: center;">
    <SfAztecGenerator Width="@($"{BarcodeSize}px")"
                      Height="@($"{BarcodeSize}px")"
                      Value="@AztecValue"
                      ForeColor="@ForeColor"
                      BackgroundColor="@BackgroundColor"
                      SymbolForm="@SelectedSymbolForm"
                      Layers="@Layers"
                      ErrorCorrectionPercentage="@ErrorCorrectionPercentage"
                      XDimension="@XDimension">
        <AztecGeneratorDisplayText Text="@DisplayTextValue" Visibility="@(!string.IsNullOrEmpty(DisplayTextValue))"></AztecGeneratorDisplayText>
    </SfAztecGenerator>
</div>

@code
{
    private string AztecValue = "AZTEC-TICKET-2026-000123";
    private string ForeColor = "black";
    private string BackgroundColor = "white";
    private int BarcodeSize = 250;
    private AztecSymbolForm SelectedSymbolForm = AztecSymbolForm.Auto;
    private List<AztecSymbolForm> SymbolForms = new() { AztecSymbolForm.Auto, AztecSymbolForm.Compact, AztecSymbolForm.FullRange };
    private int Layers = 0;
    private int ErrorCorrectionPercentage = 23;
    private double XDimension = 0;
    private string DisplayTextValue = "Boarding Pass Ticket";
}
```

### Notes on Binding

- When the user types an invalid combination, such as `Layers` 6 with `Compact`, `OnValidationFailed` fires. Add the handler from [Validation Events](#validation-events) to show the error next to the controls.
- Bind numeric controls to the same type as the component property. `XDimension` is `double` and `Layers` is `int` in this example.
