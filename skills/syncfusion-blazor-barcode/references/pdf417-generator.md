# PDF417 Generator Reference

## Contents

- Types: Standard, Compact, Micro, and Macro
- Micro layouts
- Macro segment rules
- Compaction mode
- Error correction level
- Rows and columns
- Choosing settings together
- Colors
- Component size
- Module width with XDimension
- Row height
- Quiet zone
- Margin around the symbol
- Display text
- Validation events
- Exporting the symbol as an image
- Updating the barcode from UI controls

## Types: Standard, Compact, Micro, and Macro

The `Type` property takes a `Pdf417Type` value. The default is `Standard`. Macro PDF417 is not a `Type` value. It is built from `Pdf417MacroSettings` children inside a `Standard` symbol.

| Type | What it is | Best for |
| --- | --- | --- |
| `Pdf417Type.Standard` | Full symbol with left and right row indicators and a full stop pattern | Higher capacity and reliable scanning |
| `Pdf417Type.Compact` | Truncated symbol with no right row indicator and a shorter stop pattern | Narrow space where the right edge is safe |
| `Pdf417Type.Micro` | Predefined row and column combinations | Very small labels with short data |

### Standard PDF417

Standard is the default. It supports higher data capacity and is the best choice when scanning reliability matters.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px" Height="220px" Value="SHIPMENT-ID:US-WH01-20261209-00012345">
    <Pdf417DisplayText Visibility="true" Text="Shipping Label"></Pdf417DisplayText>
</SfPdf417Generator>
```

### Compact PDF417

Compact removes the right row indicator. The symbol is narrower, but it has less protection against damage along the right edge.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px" Height="220px"
                   Type="Pdf417Type.Compact"
                   Value="PKG-20261209-004582">
    <Pdf417DisplayText Visibility="true" Text="Package ID"></Pdf417DisplayText>
</SfPdf417Generator>
```

Compact lowers the protection on the right edge. Do not use it on labels that are handled or folded there.

### Micro PDF417

Micro PDF417 suits small label areas. It differs from Standard in these ways:

- It supports 1 to 4 data columns and only the row and column pairs in the table below.
- The error correction is fixed by the chosen format. `ErrorCorrectionLevel` has no effect.
- When `RowHeight` is `0`, the row height is twice the module width.
- When both `Rows` and `Columns` are `0`, the component picks a format that holds the value.
- When you set either one, the pair must be supported and must have enough capacity for the value.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Type="Pdf417Type.Micro" Value="ASSET-1024">
    <Pdf417DisplayText Visibility="true" Text="Asset Tag" FontSize="22"></Pdf417DisplayText>
</SfPdf417Generator>
```

### Macro PDF417

Macro PDF417 splits one logical value across several linked symbols. Every symbol carries a shared file identifier. A compatible scanner reads the set and rebuilds the full value.

Declare each symbol as a `Pdf417MacroSettings` child element. Keep the `Value` as the full logical value. The component splits it across the segments.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Type="Pdf417Type.Standard"
                   Width="400px"
                   Height="420px"
                   Value="Quarterly financial report archived across multiple PDF417 symbols for reliable storage and retrieval.">
    <Pdf417MacroSettings FileName="FIN_REPORT_Q4_2026" IsLastSegment="false" />
    <Pdf417MacroSettings FileName="FIN_REPORT_Q4_2026" IsLastSegment="false" />
    <Pdf417MacroSettings FileName="FIN_REPORT_Q4_2026" IsLastSegment="true" />
    <Pdf417DisplayText Visibility="true" Text="Financial Report Archive"></Pdf417DisplayText>
</SfPdf417Generator>
```

## Micro Layouts

When `Type` is `Micro`, only the following row and column pairs are supported:

| Columns | Supported rows |
| --- | --- |
| 1 | 11, 14, 17, 20, 24, 28 |
| 2 | 8, 11, 14, 17, 20, 23, 26 |
| 3 | 6, 8, 10, 12, 15, 20, 26, 32, 38, 44 |
| 4 | 4, 6, 8, 10, 12, 15, 20, 26, 32, 38, 44 |

A supported pair can still fail when the format lacks capacity for the value. Shorten the value or move to a larger format.

## Macro Segment Rules

- Add at least two `Pdf417MacroSettings` children. Each child is one symbol in the set.
- Give every segment the same non-empty `FileName`.
- Set `IsLastSegment="true"` on exactly one segment, and it must be the final one in the set.
- Each `Pdf417MacroSettings` uses only `FileName` and `IsLastSegment`.
- Inconsistent file names, or a missing or repeated last segment, fail validation.

## Compaction Mode

The `CompactionMode` property sets how the component converts `Value` into PDF417 codewords. It takes a `Pdf417CompactionMode` value. The default is `Auto`.

| Value | Behavior | Value must contain |
| --- | --- | --- |
| `Auto` | Chooses and switches between modes to encode the value efficiently | Any supported value |
| `Text` | Text compaction for printable ASCII text | Only characters that text compaction supports |
| `Numeric` | Numeric compaction | Only the digits 0 to 9 |
| `Byte` | Encodes the value as bytes | Any value. Use it when Text or Numeric cannot represent the characters |

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px"
                   Height="200px"
                   CompactionMode="Pdf417CompactionMode.Numeric"
                   Value="12345678901234567890">
    <Pdf417DisplayText Visibility="true" Text="Tracking Number"></Pdf417DisplayText>
</SfPdf417Generator>
```

### Choosing a Mode

- Keep `Auto` for mixed content. It is the right default.
- Use `Numeric` when the value is all digits. It packs the most data into the fewest codewords.
- Use `Byte` for binary-like content or characters outside printable ASCII.
- Setting `Numeric` on a value with letters is a validation failure, not a silent fallback. Check the value before you set the mode.

## Error Correction Level

The `ErrorCorrectionLevel` property sets how much error correction the symbol carries. It takes a `Pdf417ErrorCorrectionLevel` value. The default is `Auto`.

| Value | Behavior |
| --- | --- |
| `Auto` | The component picks a level from the data size. |
| `Level0` to `Level8` | A fixed level. Level n adds 2^(n+1) error correction codewords. For example, `Level2` adds 8 and `Level5` adds 64. |

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px"
                   Height="200px"
                   ErrorCorrectionLevel="Pdf417ErrorCorrectionLevel.Level5"
                   Value="EMPLOYEE-ID:10245|NAME:JOHN SMITH|DEPT:FINANCE">
    <Pdf417DisplayText Visibility="true" Text="Employee Record"></Pdf417DisplayText>
</SfPdf417Generator>
```

### Rules for the Level

- The level applies to Standard, Compact, and Macro symbols.
- Micro symbols use the fixed level of their format. The setting has no effect on them.
- A level you set explicitly is never lowered to make the data fit. If the data does not fit with that level, validation fails.
- A higher level makes the symbol more resistant to damage and also larger.

## Rows and Columns

The `Rows` and `Columns` properties set the layout. Both default to `0`, which means automatic.

| Property | Standard, Compact, and Macro | Micro |
| --- | --- | --- |
| `Rows` | `0` (automatic) or 3 to 90 | `0` (automatic) or a row count from the Micro table |
| `Columns` | `0` (automatic) or 1 to 30 | `0` (automatic) or 1 to 4 |

A value other than `0` is fixed. The component never changes it. If the data does not fit the fixed layout, or the pair is not valid, validation fails.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px"
                   Height="250px"
                   Columns="5"
                   Value="ITEM-ID:AX7823|BATCH:1058|LOCATION:WH01">
    <Pdf417DisplayText Visibility="true" Text="Inventory Record"></Pdf417DisplayText>
</SfPdf417Generator>
```

Set `Columns` when a printed template has a fixed number of data columns. Leave it at `0` when the layout should adapt to the data.

## Choosing Settings Together

1. Set `Type` first. Micro changes which rows and columns and which error correction level apply.
2. Set `CompactionMode` to match the character set of `Value`.
3. Set `ErrorCorrectionLevel` only when the damage risk is known. Leave `Auto` otherwise.
4. Set `Rows` or `Columns` only when the template requires them.
5. If validation fails, relax the fixed settings first, then lower the error correction level.

### Gotchas

- Explicit error correction plus fixed `Rows` and `Columns` can make a valid value fail. The component will not change the layout to fit.

## Colors

- `ForeColor` sets the bars and the display text. The default is `black`.
- `BackgroundColor` sets the background, the margin, and the quiet zone. The default is `white`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px" Height="200px" ForeColor="darkblue" BackgroundColor="lightyellow" Value="SYNCFUSION"></SfPdf417Generator>
```

Keep the contrast high so that scanners can separate bars from background.

## Component Size

`Width` and `Height` set the component size. Both accept `px` and `%` values and default to `100%`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="450px" Height="200px" Value="SYNCFUSION"></SfPdf417Generator>
```

## Module Width with XDimension

`XDimension` sets the width of one module, the narrowest bar, in CSS pixels. The default is `0`.

- `0` selects **fit mode**. The component scales the modules so the symbol fills the available width and height, and centers it. The module width is uniform and the symbol is never clipped.
- A value above `0` selects **fixed mode**. The value must be at least 1. The symbol sits at the top-left corner of the margin area. If it does not fit, validation fails.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="500px" Height="250px" XDimension="2" Value="Fixed module width"></SfPdf417Generator>
```

## Row Height

`RowHeight` sets the height of each row as a multiple of the module width. The default is `0`. For Micro symbols, `0` gives a row height of twice the module width.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="500px" Height="250px" XDimension="2" RowHeight="5" Value="Taller rows"></SfPdf417Generator>
```

Increase `RowHeight` for a symbol that is read from a distance or a narrow scan line. Taller rows use more height, so check that the symbol still fits.

## Quiet Zone

`QuietZone` sets the empty area around the symbol, in modules. It accepts 0 to 30 and defaults to `2`. Scanners need this area to find the symbol. If the value is below the minimum that the selected type requires, the component applies the minimum.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="500px" Height="250px" XDimension="2" QuietZone="10" Value="SYNCFUSION"></SfPdf417Generator>
```

Do not set `QuietZone` to 0 to save space. The component raises it to the required minimum anyway.

## Margin Around the Symbol

The `Margin` value is a `Pdf417Margin` child element. It sets the space left around the barcode, outside the quiet zone. Each side defaults to `0`.

| Property | Meaning | Default |
| --- | --- | --- |
| `Left` | Space from the left side | 0 |
| `Right` | Space from the right side | 0 |
| `Top` | Space from the top side | 0 |
| `Bottom` | Space from the bottom side | 0 |

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px" Height="200px" Value="SYNCFUSION">
    <Pdf417Margin Left="20" Top="20" Right="20" Bottom="20"></Pdf417Margin>
</SfPdf417Generator>
```

## Display Text

The `Pdf417DisplayText` child element adds a caption. The text is hidden by default, so set `Visibility="true"` to show it. The text uses the `ForeColor` of the barcode.

- **Text:** The `Text` value is the caption. When `Text` is empty, the barcode `Value` is shown. Text wider than the symbol area is truncated with an ellipsis.
- **Visibility:** `true` shows the caption and `false` hides it.
- **FontFamily:** sets the font.
- **FontSize:** sets the size in pixels.
- **Alignment:** `Left`, `Center`, or `Right`. The default is `Center`.
- **Position:** `Top` or `Bottom`. The default is `Bottom`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px" Height="220px" Value="SYNCFUSION">
    <Pdf417DisplayText Visibility="true" Text="Shipping Label" FontFamily="Arial" FontSize="18" Alignment="Alignment.Left" Position="TextPosition.Top"></Pdf417DisplayText>
</SfPdf417Generator>
```

### Text Margin

`Pdf417TextMargin` sets the space around the caption. Each side defaults to `0`.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="400px" Height="220px" Value="SYNCFUSION">
    <Pdf417DisplayText Visibility="true" Text="Shipping Label">
        <Pdf417TextMargin Left="0" Top="10" Right="0" Bottom="10"></Pdf417TextMargin>
    </Pdf417DisplayText>
</SfPdf417Generator>
```

### Gotchas

- A caption takes space from the symbol area. Make room for it, or the symbol may fail to fit.
- A fixed `XDimension` with a large `RowHeight` can overflow `Height`. Recheck both after you change either value.

## Validation Events

The component validates the value and the settings before it draws. When validation fails, `OnValidationFailed` fires with a `ValidationFailedEventArgs` value. Read its `Message` property to see the issue.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator Width="300px" Height="150px" Type="Pdf417Type.Micro" CompactionMode="Pdf417CompactionMode.Numeric"
                   Value="ABC123" OnValidationFailed="@OnValidationFailed"></SfPdf417Generator>

@code
{
    public void OnValidationFailed(ValidationFailedEventArgs args)
    {
        Console.WriteLine($"PDF417 validation error: {args.Message}");
    }
}
```

The example fails on purpose. `ABC123` contains letters, and `Numeric` mode accepts only digits.

### Causes

- `Value` is empty or contains an invalid Unicode sequence.
- The value is not allowed by the chosen `CompactionMode`, such as letters in `Numeric` mode.
- The value is larger than the capacity of the chosen type or fixed layout.
- `Rows` and `Columns` do not form a supported Micro pair.
- `Rows`, `Columns`, `XDimension`, `QuietZone`, or `RowHeight` is outside its supported range.
- The configured barcode does not fit in the component's width and height.
- Macro settings have inconsistent file names, or the last-segment setting is wrong.

### Keeping the Last Valid Barcode

When a new configuration is invalid, the last valid barcode stays visible until the configuration becomes valid again. The user therefore sees a stale symbol, not a blank area. Show the `Message` next to the controls so the user knows the symbol is out of date.

## Exporting the Symbol as an Image

The `Export` method saves the symbol as an image file. The supported types are `PNG` and `JPG`. `ExportAsBase64Image` returns the image as a Base64 string instead, for upload or inline use.

Capture the component with `@ref`, then call `Export`. The docs' example awaits the call inside an `async Task` method, so follow that pattern.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator

<SfPdf417Generator @ref="Pdf417" Width="400px" Height="200px" Value="SYNCFUSION"></SfPdf417Generator>
<button @onclick="ExportImage">Export</button>

@code
{
    SfPdf417Generator Pdf417;

    private async Task ExportImage()
    {
        await Pdf417.Export("PDF417", BarcodeExportType.PNG);
    }
}
```

For a Macro set, the exported image contains every symbol of the set.

## Updating the Barcode from UI Controls

The barcode redraws when a bound property changes at runtime. The example binds a text box, a type drop-down, a color picker, and a width slider.

```cshtml
@using Syncfusion.Blazor.BarcodeGenerator
@using Syncfusion.Blazor.Inputs
@using Syncfusion.Blazor.DropDowns

<div style="margin: 20px;">
    <div style="margin-bottom: 10px;">
        <label>Value: </label>
        <SfTextBox @bind-Value="@BarcodeValue" Placeholder="Enter data"></SfTextBox>
    </div>
    <div style="margin-bottom: 10px;">
        <label>Type: </label>
        <SfDropDownList TValue="Pdf417Type" TItem="Pdf417Type" @bind-Value="@BarcodeType" DataSource="@Types"></SfDropDownList>
    </div>
    <div style="margin-bottom: 10px;">
        <label>Foreground Color: </label>
        <input type="color" @bind="@ForeColor" />
    </div>
    <div style="margin-bottom: 10px;">
        <label>Width (px): </label>
        <SfSlider @bind-Value="@BarcodeWidth" Min="200" Max="600" Step="10"></SfSlider>
    </div>
</div>

<SfPdf417Generator Width="@($"{BarcodeWidth}px")" Height="200px" Type="@BarcodeType" Value="@BarcodeValue" ForeColor="@ForeColor"></SfPdf417Generator>

@code
{
    private string BarcodeValue = "SYNCFUSION";
    private string ForeColor = "black";
    private int BarcodeWidth = 400;
    private Pdf417Type BarcodeType = Pdf417Type.Standard;
    private Pdf417Type[] Types = { Pdf417Type.Standard, Pdf417Type.Compact, Pdf417Type.Micro };
}
```

### Notes on Binding

- Choosing `Micro` in the drop-down with a long value triggers `OnValidationFailed`. Add the handler from [Validation Events](#validation-events) so the user sees why the symbol did not change.
- Bind the numeric slider to an `int` property when the component expects pixels. The width string is built with string interpolation, as shown.
