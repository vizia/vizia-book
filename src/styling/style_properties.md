# List of supported style properties

This section provides a list of the currently supported style properties in vizia. This excludes layout properties which are detailed in the [layout section](../layout/layout.md) of this guide.

Where an inline Rust modifier is available, its name generally replaces hyphens with underscores. For example, `background-color` becomes `background_color()`. Each property chapter includes an inline Rust example or notes when the property has no direct modifier.

| Property                     | Type                 | Initial Value     | Inherited | Animatable |
|------------------------------|----------------------|-------------------|-----------|------------|
| [`display`](layer.md#display) | `Display`            | `flex`            | No        | Yes        |
| [`visibility`](layer.md#visibility) | `Visibility` | `visible`         | No        | No         |
| [`overflow`](layer.md#overflow) | `Overflow`          | `visible`         | No        | No         |
| [`overflow-x`](layer.md#overflow) | `Overflow`        | `visible`         | No        | No         |
| [`overflow-y`](layer.md#overflow) | `Overflow`        | `visible`         | No        | No         |
| [`clip-path`](layer.md#clip-path) | `ClipPath`         | `none`            | No        | Yes        |
| [`opacity`](layer.md#opacity) | `Opacity`            | `1.0`             | No        | Yes        |
| [`z-index`](layer.md#z-index) | `i32`                | `0`               | No        | No         |
| [`blend-mode`](layer.md#blend-mode) | `BlendMode`     | `normal`          | No        | No         |
| [`backdrop-filter`](effects.md#backdrop-filter) | `Filter` | `none`         | No        | Yes        |
| [`filter`](effects.md#filter) | `Filter`              | `none`            | No        | Yes        |
| [`background-color`](background.md#background-color) | `Color` | `transparent` | No | Yes |
| [`background-image`](background.md#background-image) | `Vec<BackgroundImage>` | `none` | No | Yes |
| [`background-position`](background.md#background-position) | `Vec<Position>` | `center` | No | Yes |
| [`background-repeat`](background.md#background-repeat) | `Vec<BackgroundRepeat>` | `repeat` | No | No |
| [`background-size`](background.md#background-size) | `Vec<BackgroundSize>` | `auto auto` | No | Yes |
| [`fill`](other.md#fill) | `Color`              | `transparent`     | No        | Yes        |
| [`border`](border.md#border-shorthand) | shorthand     |                   |           |            |
| [`border-top`](border.md#side-specific-borders) | shorthand |                 |           |            |
| [`border-right`](border.md#side-specific-borders) | shorthand |                |           |            |
| [`border-bottom`](border.md#side-specific-borders) | shorthand |               |           |            |
| [`border-left`](border.md#side-specific-borders) | shorthand |                 |           |            |
| [`border-color`](border.md#border-color) | `Color`       | `transparent`     | No        | Yes        |
| [`border-top-color`](border.md#side-specific-borders) | `Color` | `transparent` | No | Yes |
| [`border-right-color`](border.md#side-specific-borders) | `Color` | `transparent` | No | Yes |
| [`border-bottom-color`](border.md#side-specific-borders) | `Color` | `transparent` | No | Yes |
| [`border-left-color`](border.md#side-specific-borders) | `Color` | `transparent` | No | Yes |
| [`border-style`](border.md#border-style) | `BorderStyle` | `solid`        | No        | No         |
| [`border-top-style`](border.md#side-specific-borders) | `BorderStyleKeyword` | `solid` | No | No |
| [`border-right-style`](border.md#side-specific-borders) | `BorderStyleKeyword` | `solid` | No | No |
| [`border-bottom-style`](border.md#side-specific-borders) | `BorderStyleKeyword` | `solid` | No | No |
| [`border-left-style`](border.md#side-specific-borders) | `BorderStyleKeyword` | `solid` | No | No |
| [`border-width`](border.md#border-width) | `BorderWidth`  | `0`               | No        | Yes        |
| [`border-top-width`](border.md#side-specific-borders) | `BorderWidthValue` | `0` | No | Yes |
| [`border-right-width`](border.md#side-specific-borders) | `BorderWidthValue` | `0` | No | Yes |
| [`border-bottom-width`](border.md#side-specific-borders) | `BorderWidthValue` | `0` | No | Yes |
| [`border-left-width`](border.md#side-specific-borders) | `BorderWidthValue` | `0` | No | Yes |
| [`caret-color`](text.md#caret-color) | `Color`        | `transparent`     | Yes       | Yes        |
| [`color`](text.md#color) | `Color`                  | `transparent`     | Yes       | Yes        |
| [`corner-radius`](corner.md#corner-radius) | `CornerRadius` | `0`           | No        | Yes        |
| [`corner-top-left-radius`](corner.md#corner-radius) | `LengthOrPercentage` | `0` | No | Yes |
| [`corner-top-right-radius`](corner.md#corner-radius) | `LengthOrPercentage` | `0` | No | Yes |
| [`corner-bottom-left-radius`](corner.md#corner-radius) | `LengthOrPercentage` | `0` | No | Yes |
| [`corner-bottom-right-radius`](corner.md#corner-radius) | `LengthOrPercentage` | `0` | No | Yes |
| [`cursor`](other.md#cursor) | `CursorIcon`          | `default`         | No        | No         |
| [`font-family`](text.md#font-family) | `FontFamily`   |                   | Yes       | No         |
| [`font-size`](text.md#font-size) | `FontSize`          | `16`              | Yes       | Yes        |
| [`font-slant`](text.md#font-slant) | `FontSlant`       | `normal`          | Yes       | No         |
| [`font-weight`](text.md#font-weight) | `FontWeight`    | `regular`         | Yes       | No         |
| [`font-width`](text.md#font-width) | `FontWidth`        | `normal`          | Yes       | No         |
| [`font-variation-settings`](text.md#font-variation-settings) | `Vec<FontVariation>` | `none` | Yes | No |
| [`line-clamp`](text.md#line-clamp) | `LineClamp`       | `1`               | No        | No         |
| [`letter-spacing`](text.md#letter-spacing) | `LetterSpacing` | `normal`      | Yes       | No         |
| [`line-height`](text.md#line-height) | `LineHeight`     | `normal`          | Yes       | No         |
| [`text-decoration-color`](text.md#text-decoration-color-and-style) | `Color` | `currentColor` | Yes | Yes |
| [`text-decoration-style`](text.md#text-decoration-color-and-style) | `TextDecorationStyle` | `solid` | Yes | No |
| [`outline`](outline.md#outline-shorthand) | shorthand          |                   | No        |            |
| [`outline-color`](outline.md#outline-color) | `Color`          | `transparent`     | No        | Yes        |
| [`outline-offset`](outline.md#outline-offset) | `LengthOrPercentage` | `0`        | No        | Yes        |
| [`outline-width`](outline.md#outline-width) | `BorderWidth`    | `0`               | No        | Yes        |
| [`pointer-events`](other.md#pointer-events) | `PointerEvents` | `auto`           | No        | No         |
| [`rotate`](transform.md#rotate) | `Angle`              | `0`               | No        | Yes        |
| [`scale`](transform.md#scale) | `Scale`                | `1`               | No        | Yes        |
| [`selection-color`](text.md#selection-color) | `Color`       | `transparent`     | Yes       | Yes        |
| [`shadow`](effects.md#shadows) | `Shadow`              |                   | No        | Yes        |
| [`text-align`](text.md#text-align) | `TextAlign`        | `start`           | No        | No         |
| [`text-decoration`](text.md#text-decoration) | shorthand       |                   |           |            |
| [`text-decoration-line`](text.md#text-decoration-line) | `TextDecorationLine` | `none` | Yes | No |
| [`text-overflow`](text.md#text-overflow) | `TextOverflow`   | `clip`            | No        | No         |
| [`text-stroke`](text.md#text-stroke) | `TextStroke`      | `none`            | Yes       | No         |
| [`text-stroke-width`](text.md#text-stroke) | `Length`       | `0`               | Yes       | No         |
| [`text-stroke-style`](text.md#text-stroke) | `TextStrokeStyle` | `solid`           | Yes       | No         |
| [`text-wrap`](text.md#text-wrap) | `bool`              | `true`            | No        | No         |
| [`underline-thickness`](text.md#decoration-thickness) | `LengthOrPercentage` | `auto` | Yes | No |
| [`overline-thickness`](text.md#decoration-thickness) | `LengthOrPercentage` | `auto` | Yes | No |
| [`strikethrough-thickness`](text.md#decoration-thickness) | `LengthOrPercentage` | `auto` | Yes | No |
| [`transform`](transform.md#transform) | `Vec<Transform>`   | `none`            | No        | Yes        |
| [`transform-origin`](transform.md#transform-origin) | `Position`   |                   | No        | Yes        |
| [`transition`](../animation/transitions.md) | `Vec<Transition>` | `none`        | No        | No         |
| [`translate`](transform.md#translate) | `Translate`       |                   | No        | Yes        |