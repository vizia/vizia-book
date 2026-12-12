# Effects

<a id="shadows"></a>

## Box Shadow

The `box-shadow` property adds shadow effects around a view's frame.
`shadow` is Vizia's CSS alias. You can set multiple shadows separated by
commas. A shadow is described by X and Y offsets, blur and spread radius,
and color. Length resolution and animation behavior are not fully equivalent
to browser CSS.

```css
/* A color and two length values */
/* <color> | <length> | <length> */
box-shadow: red 60px -16px;

/* Three length values and a color */
/* <length> | <length> | <length> | <color> */
box-shadow: 10px 5px 5px black;

/* Four length values and a color */
/* <length> | <length> | <length> | <length> | <color> */
box-shadow: 2px 2px 2px 1px rgb(0 0 0 / 20%);

/* inset, length values, and a color */
/* <inset> | <length> | <length> | <color> */
box-shadow: inset 5px 1px gold;

/* Any number of shadows, separated by commas */
box-shadow:
  3px 3px red inset,
  -1px 0 4px olive;
```

### Inline Rust

Use `box_shadow` to replace the full shadow list:

```rust,ignore
Element::new(cx).box_shadow(vec![
    Shadow::from(ShadowBuilder::new()
        .x_offset(Pixels(3.0))
        .y_offset(Pixels(3.0))
        .blur(Pixels(6.0).into())
        .color(Color::black())),
]);
```

The Vizia modifier `shadows` also replaces the list; `shadow` appends one
shadow instead. `box_shadow` accepts a signal containing a list of shadows.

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

