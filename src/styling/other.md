# Other Properties

## Fill

The `fill` property sets the fill color used when drawing SVG content in a view.

```css
fill: red;
```

### Inline Rust

```rust,ignore
Svg::new(
	cx,
	r#"<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16"><circle cx="8" cy="8" r="6" fill="red"/></svg>"#,
)
.fill(Color::green());
```

## Cursor

The `cursor` property sets the mouse cursor, if any, to show when the mouse pointer is over a view.

```css
/* Keyword value */
cursor: auto;
cursor: pointer;
/* … */
cursor: zoom-out;
```

### Inline Rust

```rust,ignore
Element::new(cx).cursor(CursorIcon::Hand);
```

## Pointer Events

The `pointer-events` property sets under what circumstances (if any) a view can become the target of pointer events.

```css
/* Keyword values */
pointer-events: auto;
pointer-events: none;
```

### Inline Rust

```rust,ignore
Element::new(cx).pointer_events(PointerEvents::None);
```