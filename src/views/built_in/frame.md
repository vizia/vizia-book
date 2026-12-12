# Frame

`Frame` groups related content inside a bordered container. An optional title can sit across the top border, similar to an HTML `fieldset`.

## Constructing a Frame

Create an untitled frame with `Frame::new`:

```rust,ignore
Frame::new(cx, |cx| {
    Label::new(cx, "Account settings");
});
```

Use `Frame::with_title` when the group needs a visible label. The title closure returns a view; the content closure can create one or more child views.

```rust,ignore
Frame::with_title(
    cx,
    |cx| Label::new(cx, "Profile"),
    |cx| {
        Textbox::new(cx, name);
        Button::new(cx, |cx| Label::new(cx, "Save"))
            .on_press(|cx| cx.emit(AppEvent::Save));
    },
)
.title_position(FrameTitlePosition::TopLeft);
```

## Title Position

`title_position` accepts `FrameTitlePosition::TopLeft`, `TopCenter`, or `TopRight`. The default is `TopLeft`.

## Styling

The root element uses the `frame` selector. The optional title has the `frame-title` class and one of `left`, `center`, or `right` according to its position.

## Accessibility

Use a concise title that identifies the grouped controls. Keep the individual controls' labels and accessible descriptions meaningful; the frame title does not replace them.