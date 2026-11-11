# Aspect Ratio

The `aspect-ratio` property sets a preferred width-to-height ratio for a view. It works with the view's size and constraints; it does not force both dimensions when both are independently specified.

```css
.preview {
    width: 100%;
    aspect-ratio: 16 / 9;
}
```

## Inline Rust

Use the `aspect_ratio` layout modifier. A number represents width divided by height:

```rust,ignore
Element::new(cx)
    .width(Stretch(1.0))
    .aspect_ratio(16.0 / 9.0);
```

## See Also

- [Size](size.md)
- [Constraints](constraints.md)