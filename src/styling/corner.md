# Corner Properties

<a id="corner-radius"></a>

## Border Radius

The `border-radius` property rounds the corners of a view's outer border edge.
Vizia also accepts the alias `corner-radius`. A single radius gives each
corner a circular arc; elliptical radii are not supported.

```css
/* Radius is set for all 4 sides */
border-radius: 10px;

/* top-left-and-bottom-right | top-right-and-bottom-left */
border-radius: 10px 5%;

/* top-left | top-right-and-bottom-left | bottom-right */
border-radius: 2px 4px 2px;

/* top-left | top-right | bottom-right | bottom-left */
border-radius: 1px 0 3px 4px;
```

Individual radii can be set with `border-top-left-radius`,
`border-top-right-radius`, `border-bottom-right-radius`, and
`border-bottom-left-radius`. Their Vizia aliases replace `border` with
`corner`, for example `corner-top-left-radius`.

A circular shape can be achieved by setting the corner radius to 50%:

```css
border-radius: 50%;
```

### Inline Rust

Use `border_radius` for all corners, or the individual border-radius modifiers:

```rust,ignore
Element::new(cx)
	.border_radius(Pixels(10.0))
	.border_top_left_radius(Pixels(16.0))
	.border_top_right_radius(Pixels(4.0))
	.border_bottom_right_radius(Pixels(4.0))
	.border_bottom_left_radius(Pixels(16.0));
```

The Vizia aliases `corner_radius` and `corner_*_radius` accept the same
values and signals.

## Corner Shape

Corner-shape and corner-smoothing properties and modifiers were removed.
Use corner radii for rounded corners; there is no equivalent smoothing setting.

