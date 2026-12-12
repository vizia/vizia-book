# Layout Type (Direction)

The `layout-type` determines how a parent arranges its children. Use
`layout-type: column` for a vertical stack, `row` for a horizontal stack,
`grid` for a grid, or `overlay` to place children on top of each other.
`ZStack` uses overlay layout by default.

![layout_type](../layout/images/layout_type.svg)

## 

The `layout-type` of a view can be specified using the respective layout modifier:

```rust,ignore
VStack::new(cx, |cx|{
    Label::new(cx, "Hello");
    Label::new(cx, "World");
})
.layout_type(LayoutType::Row);
```

For the CSS name, `.flex_direction(LayoutType::Row)` is an alias for
`.layout_type(...)`. Both use Vizia layout behavior rather than full CSS
flexbox.

Or in CSS:

```css
.container {
    layout-type: row;
}
```
