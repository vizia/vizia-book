# Drag and Drop

Views can provide drag data and respond to drops. A drag preview can be built
with `on_drag_view`; `on_drag_enter` and `on_drag_leave` are useful for
highlighting drop targets.

```rust,ignore
// Define what data to store when a view is dragged.
Element::new(cx)
    .on_drag(|ex| ex.set_drop_data(ex.current()))
    .on_drag_view(|cx| Element::new(cx).size(Pixels(30.0)));

// Define what should happen if a view is dropped on.
Element::new(cx)
    .on_drop(|ex, drop_data|{
        if let DropData::Id(id) = drop_data {
            // Get the background color of the dragged view.
            let bg = ex.with_current(id, |ex| ex.background_color());
            // Set the background color of the drop target view 
            // to the background color of the dragged view.
            ex.set_background_color(bg);
        }
    });
```

## Files Dragged From the OS

Drop targets receive `DropData::Files` as well as in-app drag data:

```rust,ignore
Element::new(cx).on_drop(|_cx, data| {
    if let DropData::Files(paths) = data {
        println!("Dropped: {paths:?}");
    }
});
```

Models and views can also handle `WindowEvent::FileDrag`, which provides the
files, phase, and optional pointer position. When the backend supplies a
position, the event targets the view under the drag and bubbles upward. See the complete
[drag-and-drop example](https://github.com/vizia/vizia/blob/main/examples/dragdrop.rs).