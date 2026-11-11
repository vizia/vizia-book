# Effects

## Shadows

The `shadow` property adds shadow effects around a view's frame. You can set multiple shadows separated by commas. A shadow is described by X and Y offsets relative to the element, blur and spread radius, and color.

```css
/* A color and two length values */
/* <color> | <length> | <length> */
shadow: red 60px -16px;

/* Three length values and a color */
/* <length> | <length> | <length> | <color> */
shadow: 10px 5px 5px black;

/* Four length values and a color */
/* <length> | <length> | <length> | <length> | <color> */
shadow: 2px 2px 2px 1px rgb(0 0 0 / 20%);

/* inset, length values, and a color */
/* <inset> | <length> | <length> | <color> */
shadow: inset 5em 1em gold;

/* Any number of shadows, separated by commas */
shadow:
  3px 3px red inset,
  -1em 0 0.4em olive;
```

### Inline Rust

Use `shadow` to add one shadow, or `shadows` to replace the full shadow list:

```rust,ignore
Element::new(cx).shadow(
    ShadowBuilder::new()
        .x_offset(Pixels(3.0))
        .y_offset(Pixels(3.0))
        .blur(Pixels(6.0).into())
        .color(Color::black()),
);
```

## Backdrop Filter

The `backdrop-filter` property allows you apply a blur effect to the area behind a view. Because it applies to everything behind the view, to see the effect the view or its background needs to be transparent or partially transparent.

```css
backdrop-filter: blur(2px);
```

### Inline Rust

```rust,ignore
Element::new(cx).backdrop_filter(Filter::Blur(Pixels(2.0).into()));
```

## Filter

The `filter` property applies an effect to the view's rendered content. It accepts the same filter values as `backdrop-filter`, but affects the view itself rather than the content behind it.

```css
filter: blur(2px);
```

### Inline Rust

```rust,ignore
Element::new(cx).filter(Filter::Blur(Pixels(2.0).into()));
```

