# Outline Properties

## Outline (shorthand)

The `outline` property is shorthand for [`outline-width`](#outline-width) and [`outline-color`](#border-color).

```css
/* width | color */
outline: 2px red;
```

### Inline Rust

There is no single outline shorthand modifier. Set its width and color separately:

```rust,ignore
Element::new(cx)
	.outline_width(Pixels(2.0))
	.outline_color(Color::red());
```

## Outline Width

The `outline-width` property sets the width of a view's outline.

```css
outline-width: 5px;
outline-width: 20%;
```

### Inline Rust

```rust,ignore
Element::new(cx).outline_width(Pixels(2.0));
```

## Outline Offset

The outline-offset property sets the amount of space between an outline and the edge or border of a view.

```css
/* <length> values */
outline-offset: 3px;
```

### Inline Rust

```rust,ignore
Element::new(cx).outline_offset(Pixels(3.0));
```

## Outline Color

The `outline-color` property sets the color of a view's outline.

```css
outline-color: red;
outline-color: #566;
```

### Inline Rust

```rust,ignore
Element::new(cx).outline_color(Color::red());
```
