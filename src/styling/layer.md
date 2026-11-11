# Layer Properties

## Display

The `display` property controls whether a view participates in layout and rendering. Setting it to `none` removes the view from both; unlike `visibility: hidden`, it does not reserve layout space.

```css
display: flex;
display: none;
```

### Inline Rust

```rust,ignore
Element::new(cx).display(Display::None);
```

## Visibility

The visibility property shows or hides a view without affecting its layout.

```css
/* Keyword values */
visibility: visible;
visibility: hidden;
```

### Inline Rust

```rust,ignore
Element::new(cx).visibility(Visibility::Hidden);
```

## Opacity

The `opacity` property determines how much of the content behind a view can be seen.

```css
opacity: 0.9;

opacity: 90%;
```

### Inline Rust

Opacity is a value from `0.0` (transparent) to `1.0` (opaque):

```rust,ignore
Element::new(cx).opacity(0.9);
```

## Blend mode

The `blend-mode` property determines how a view's content should blend with the content of the view's behind it.

```css
/* Keyword values */
blend-mode: normal;
blend-mode: multiply;
blend-mode: screen;
blend-mode: overlay;
blend-mode: darken;
blend-mode: lighten;
blend-mode: color-dodge;
blend-mode: color-burn;
blend-mode: hard-light;
blend-mode: soft-light;
blend-mode: difference;
blend-mode: exclusion;
blend-mode: hue;
blend-mode: saturation;
blend-mode: color;
blend-mode: luminosity;
blend-mode: plus;
```

### Inline Rust

There is no inline Rust modifier for `blend-mode` currently. Set it in a stylesheet.

## Z-Index

The `z-index` property determines the z-order of a view and its descendants. Overlapping elements with a larger z-index cover those with a smaller one.

### Inline Rust

```rust,ignore
Element::new(cx).z_index(1);
```

## Overflow

The overflow shorthand property sets the desired behavior when content does not fit in the view's bounds in the horizontal and/or vertical direction.

```css
/* Keyword values */
overflow: visible;
overflow: hidden;
overflow: hidden visible;
```

The overflow can be set for each axis using the `overflow-x` and `overflow-y` properties.

```css
.scroll-region {
	overflow-x: hidden;
	overflow-y: visible;
}
```

### Inline Rust

Use `overflow` for both axes, or `overflowx` and `overflowy` to set them separately:

```rust,ignore
Element::new(cx)
	.overflow(Overflow::Hidden)
	.overflowx(Overflow::Visible)
	.overflowy(Overflow::Hidden);
```

The Rust modifiers are named `overflowx` and `overflowy` (without an underscore).

## Clip Path

The `clip-path` property creates a clipping region that sets what part of an element should be shown. Parts that are inside the region are shown, while those outside are hidden.

```css
/* Keyword values */
clip-path: auto;

/* <basic-shape> values */
clip-path: inset(100px 50px);
clip-path: rect(5px 5px 160px 145px);
```

### Inline Rust

Pass a length or a `ClipPath` value to `clip_path`:

```rust,ignore
Element::new(cx).clip_path(Pixels(10.0));
```