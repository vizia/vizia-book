# Background Properties

## Background Color

Sets the `background-color` of a view.

```css
/* Keyword values */
background-color: red;
background-color: indigo;

/* Hexadecimal value */
background-color: #bbff00; /* Fully opaque */
background-color: #bf0; /* Fully opaque shorthand */
background-color: #11ffee00; /* Fully transparent */
background-color: #1fe0; /* Fully transparent shorthand */
background-color: #11ffeeff; /* Fully opaque */
background-color: #1fef; /* Fully opaque shorthand */

/* RGB value */
background-color: rgb(255 255 128); /* Fully opaque */
background-color: rgb(117 190 218 / 50%); /* 50% transparent */

/* HSL value */
background-color: hsl(50 33% 25%); /* Fully opaque */
background-color: hsl(50 33% 25% / 75%); /* 75% opaque, i.e. 25% transparent */

```

The background color is rendered behind any [`background-image`](#background-image) but will show through any transparency in the image.

### Inline Rust

Use the `background_color` modifier on a view handle:

```rust,ignore
Element::new(cx).background_color(Color::rgb(40, 120, 200));
```

## Background Image

The `background-image` property sets one or more background images on a view.

```css
/* single image */
background-image: linear-gradient(black, white);
background-image: url("cat-front.png");

/* multiple images */
background-image: linear-gradient(black, transparent),
  linear-gradient(red, blue);
```

The first image is drawn on top. Per-layer size, position, and repeat values
cycle when fewer values than images are supplied. Gradient and SVG backgrounds
also support sizing and tiling, subject to Vizia's
[CSS limitations](https://github.com/vizia/vizia/blob/main/CSS_DIFFERENCES.md).

### Inline Rust

Pass a CSS image value to `background_image`, or use `background_gradient` for a gradient:

```rust,ignore
Element::new(cx).background_image("url(\"images/photo.png\")");
```

### Loading and Referencing an Image

Register a stable image key with `cx.add_image()`, then use that key inside `url(...)` in either Rust or CSS:

```rust,ignore
cx.add_image(
  "app.banner",
  "resources/images/banner.png",
  ImageRetentionPolicy::DropWhenNoObservers,
  None,
);

Element::new(cx).background_image("url(\"app.banner\")");
```

```css
.banner {
  background-image: url("app.banner");
}
```

See [Images](../resources/images.md) for image loading and retention, and [Resource Loaders](../resources/resource_loaders.md) for custom sources and URLs.

## Background Shorthand

The `background` shorthand combines image, position, size, repeat, and color.
Separate multiple layers with commas; the color belongs in the last layer.

```css
.banner {
    background: url("app.banner") center / contain no-repeat, #202020;
}
```

Attachment, origin, clip, and `var()` substitution in this shorthand are not
supported.

## Background Size

The `background-size` property sets the size of the view's background image. The image can be left to its natural size, stretched, or constrained to fit the available space.

```css
/* Keyword values */
background-size: cover;
background-size: contain;

/* One-value syntax */
/* the width of the image (height becomes 'auto') */
background-size: 50%;
background-size: 3.2em;
background-size: 12px;
background-size: auto;

/* Two-value syntax */
/* first value: width of the image, second value: height */
background-size: 50% auto;
background-size: 3em 25%;
background-size: auto 6px;
background-size: auto auto;

/* Multiple backgrounds */
background-size: auto, auto; /* Not to be confused with `auto auto` */
background-size: 50%, 25%, 25%;
background-size: 6px, auto, contain;
```

### Inline Rust

`background_size` accepts a vector of `BackgroundSize` values:

```rust,ignore
Element::new(cx).background_size(vec![BackgroundSize::Cover]);
```

## Background Repeat

The `background-repeat` property controls whether a background image repeats along either axis.

```css
background-repeat: repeat;
background-repeat: no-repeat;
background-repeat: repeat-x;
background-repeat: repeat-y;
background-repeat: space round;
```

### Inline Rust

```rust,ignore
Element::new(cx).background_repeat(vec![BackgroundRepeat::NoRepeat]);
```

## Background Position

The `background-position` CSS property sets the initial position for each background image.

```css
/* Keyword values */
background-position: top;
background-position: bottom;
background-position: left;
background-position: right;
background-position: center;

/* <percentage> values */
background-position: 25% 75%;

/* <length> values */
background-position: 0 0;
background-position: 1cm 2cm;
background-position: 10ch 8em;

/* Multiple images */
background-position: 0 0, center;
background-position: right 10px bottom 5px;
```

Edge offsets do not support relative lengths or general mixed-unit `calc()`.

### Inline Rust

`background_position` accepts a vector of `Position` values:

```rust,ignore
Element::new(cx).background_position(vec![Position::center()]);
```