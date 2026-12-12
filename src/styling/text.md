# Text Properties

## Font Family

The `font-family` property specifies a prioritized list of one or more font family names and/or generic family names for the selected view.

```css
/* A font family name and a generic family name */
font-family: "Gill Sans Extrabold", sans-serif;
font-family: "Goudy Bookletter 1911", sans-serif;

/* A generic family name only */
font-family: serif;
font-family: sans-serif;
font-family: monospace;
font-family: cursive;
font-family: fantasy;
```

### Inline Rust

Provide a list of `FamilyOwned` values. Wrap named fonts in `Named` and generic families in `Generic`:

```rust,ignore
Label::new(cx, "Text").font_family(vec![FamilyOwned::Named("Example Sans".into())]);
```

## Font Size

The `font-size` property sets the size of the font. 

```css
/* <absolute-size> values */
font-size: xx-small;
font-size: x-small;
font-size: small;
font-size: medium;
font-size: large;
font-size: x-large;
font-size: xx-large;
font-size: xxx-large;

/* <length> values */
font-size: 12px;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Text").font_size(18.0);
```

## Font Weight

The `font-weight` property determines the weight (or boldness) of the font. The weights available depend on the [`font-family`](#font-family) that is currently set.

```css
/* <font-weight-absolute> keyword values */
font-weight: normal;
font-weight: bold;

/* <font-weight-absolute> numeric values [1,1000] */
font-weight: 100;
font-weight: 200;
font-weight: 300;
font-weight: 400; /* normal */
font-weight: 500;
font-weight: 600;
font-weight: 700; /* bold */
font-weight: 800;
font-weight: 900;
font-weight: bolder;
font-weight: lighter;
```

`bolder` and `lighter` resolve relative to the inherited weight. Relative
font-size keywords such as `smaller` and `larger` are not supported.

### Inline Rust

```rust,ignore
Label::new(cx, "Text").font_weight(FontWeightKeyword::Bold);
```

<a id="font-slant"></a>

## Font Style

The `font-style` property selects a normal, italic, or oblique face from its
[`font-family`](#font-family). `font-slant` is Vizia's alias. Oblique angles
are not supported.

```css
font-style: normal;
font-style: italic;
font-style: oblique;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Text").font_style(FontSlant::Italic);
```

The Vizia alias is `font_slant(...)`.

<a id="font-width"></a>

## Font Stretch

The `font-stretch` property selects a normal, condensed, or expanded face
from a font. `font-width` is Vizia's alias. Use the named values below:
percentage values are currently not mapped correctly to font widths.

```css
/* keyword values */
font-stretch: normal;
font-stretch: ultra-condensed;
font-stretch: extra-condensed;
font-stretch: condensed;
font-stretch: semi-condensed;
font-stretch: semi-expanded;
font-stretch: expanded;
font-stretch: extra-expanded;
font-stretch: ultra-expanded;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Text").font_stretch(FontWidth::Condensed);
```

The Vizia alias is `font_width(...)`.

## Font Variation Settings

The `font-variation-settings` property provides low-level control over variable font characteristics by letting you specify the four letter axis names of the characteristics you want to vary along with their values.

```css
/* Set values for variable font axis names */
font-variation-settings: "xhgt" 0.7;
```

### Inline Rust

Each value can be created from the same quoted-axis syntax used in CSS:

```rust,ignore
Label::new(cx, "Text")
	.font_variation_settings(vec![FontVariation::from("\"wght\" 650")]);
```

## Text Color and Selection

### Color

The `color` property sets the text color.

```css
color: #202020;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Text").color(Color::rgb(32, 32, 32));
```

### Caret Color

The `caret-color` property sets the insertion caret color in editable text views.

```css
caret-color: red;
```

### Inline Rust

```rust,ignore
Textbox::new(cx, text).caret_color(Color::red());
```

### Selection Color

The `selection-color` property sets the highlight color for selected text.

```css
selection-color: #b8dcff;
```

### Inline Rust

```rust,ignore
Textbox::new(cx, text).selection_color(Color::rgb(184, 220, 255));
```

## Text Layout

### Text Align

The `text-align` property aligns text within its line box.

```css
text-align: center;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Centered").text_align(TextAlign::Center);
```

### Text Overflow

The `text-overflow` property chooses how clipped text is indicated.

```css
text-overflow: ellipsis;
```

### Inline Rust

```rust,ignore
Label::new(cx, "A long label").text_overflow(TextOverflow::Ellipsis);
```

### Text Wrap

The `text-wrap` property enables or disables wrapping within a text view.

```css
text-wrap: nowrap;
text-wrap: wrap;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Single line").text_wrap(false);
```

### Letter Spacing

The `letter-spacing` property adjusts the spacing between characters.

```css
letter-spacing: 1px;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Spaced").letter_spacing(Length::px(1.0));
```

### Line Height

The `line-height` property controls the distance between text baselines. It accepts a number multiplier, percentage, or length.

```css
line-height: 1.4;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Text").line_height(1.4);
```

### Line Clamp

The `line-clamp` property limits how many lines of text are displayed.

```css
line-clamp: 3;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Long text").line_clamp(3u32);
```

## Text Decoration and Stroke

### Text Decoration

The `text-decoration` shorthand combines a decoration line, style, and color.

```css
text-decoration: underline wavy red;
```

### Inline Rust

There is no single `text_decoration` modifier. Use `text_decoration_line` for the decoration line; use a stylesheet for the other shorthand components.

### Text Decoration Line

Use `text-decoration-line` to select underline, overline, or strikethrough decorations.

```css
text-decoration-line: underline;
```

### Inline Rust

```rust,ignore
Label::new(cx, "Underlined")
	.text_decoration_line(TextDecorationLine::Underline);
```

### Text Decoration Color and Style

The `text-decoration-color` and `text-decoration-style` properties set the decoration's color and pattern.

```css
text-decoration-color: red;
text-decoration-style: wavy;
```

### Inline Rust

These properties currently have no dedicated inline modifiers; set them in a stylesheet.

### Text Stroke

The `text-stroke` shorthand sets the text outline width and paint style.

```css
text-stroke: 1px stroke;
```

### Inline Rust

There is no single `text_stroke` modifier. Set the supported components separately:

```rust,ignore
Label::new(cx, "Outlined")
	.text_stroke_width(Length::px(1.0))
	.text_stroke_style(TextStrokeStyle::Stroke);
```

The `text-stroke-width` and `text-stroke-style` properties can also be set independently. Their inline modifiers are `text_stroke_width` and `text_stroke_style`.

### Decoration Thickness

The `underline-thickness`, `overline-thickness`, and `strikethrough-thickness` properties set the thickness for each decoration line.

```css
underline-thickness: 2px;
overline-thickness: 1px;
strikethrough-thickness: 1px;
```

These thickness properties currently have no dedicated inline modifiers; set them in a stylesheet.