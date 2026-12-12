# Padding

The `padding` property, Shorthand for `padding-left`, `padding-top`, `padding-right`, and `padding-bottom`, determines the spacing between the parent bounds and the children of a view. It can be specified as pixels or a percentage.

![padding](../layout/images/padding.svg)

## 

The `padding-left`, `padding-top`, `padding-right`, and `padding-bottom` of a view can be specified using the respective layout modifiers:

```rust,ignore
Label::new(cx, "Hello World")
    .background_color(Color::gray())
    .padding_left(Pixels(5.0))
    .padding_top(Pixels(10.0))
    .padding_right(Pixels(15.0))
    .padding_bottom(Pixels(20.0));
```

The `padding` modifier can also be used to set all four sides simultaneously:

```rust,ignore
Label::new(cx, "Hello World")
    .background_color(Color::gray())
    .padding(Pixels(20.0));
```

Or in CSS:

```css
.hello_label {
    padding-left: 5px;
    padding-top: 10px;
    padding-right: 15px;
    padding-bottom: 20px;
}
```

The CSS shorthand also accepts two, three, or four values using the usual
top/right/bottom/left order. For example, `padding: 8px 12px;` sets the
vertical and horizontal sides respectively. Compound `var()` substitution is
not supported in these shorthand values.