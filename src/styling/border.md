# Border Properties

## Border (shorthand)

The border property is shorthand for [`border-width`](#border-width), [`border-style`](#border-style), and [`border-color`](#border-color), and sets the border of a view.

```css
/* style */
border: solid;

/* width | style */
border: 2px dashed;

/* style | color */
border: solid red;

/* width | style | color */
border: 5px dashed green;
```

### Inline Rust

There is no single border shorthand modifier. Chain the width, style, and color modifiers:

```rust,ignore
Element::new(cx)
	.border_width(Pixels(2.0))
	.border_style(BorderStyleKeyword::Dashed)
	.border_color(Color::red());
```

## Border Width

The [`border-width`](https://docs.vizia.dev/vizia/modifiers/trait.StyleModifiers.html#method.border_width) property sets the width of a view's border.

```css
border-width: 5px;
border-width: 20%;
```

### Inline Rust

```rust,ignore
Element::new(cx).border_width(Pixels(2.0));
```

## Border Style

The [`border-style`](https://docs.vizia.dev/vizia/modifiers/trait.StyleModifiers.html#method.border_style) property sets the style of a view's border.

```css
border-style: none;
border-style: solid;
border-style: dashed;
border-style: dotted;
```

### Inline Rust

```rust,ignore
Element::new(cx).border_style(BorderStyleKeyword::Dashed);
```

## Border Color

The [`border-color`](https://docs.vizia.dev/vizia/modifiers/trait.StyleModifiers.html#method.border_color) property sets the color of a view's border.

```css
border-color: red;
border-color: #566;
```

### Inline Rust

```rust,ignore
Element::new(cx).border_color(Color::red());
```

## Side-Specific Borders

The `border-top`, `border-right`, `border-bottom`, and `border-left` shorthand properties set a single side's width, style, and color. The corresponding `border-{side}-width`, `border-{side}-style`, and `border-{side}-color` properties can also be set independently.

```css
.panel {
	border-top: 2px solid red;
	border-right-width: 1px;
	border-bottom-style: dashed;
	border-left-color: blue;
}
```

### Inline Rust

There are no side shorthand modifiers. Use the side-specific modifiers; for example:

```rust,ignore
Element::new(cx)
	.border_top_width(Pixels(2.0))
	.border_top_style(BorderStyleKeyword::Solid)
	.border_top_color(Color::red())
	.border_right_width(Pixels(1.0))
	.border_bottom_style(BorderStyleKeyword::Dashed)
	.border_left_color(Color::blue());
```