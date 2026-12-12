# Multiple Windows

`Application::new()` does not create a default window. Declare every application window with the [`Window`](https://docs.vizia.dev/vizia_winit/window/struct.Window.html) view:

```rust,ignore
use vizia::prelude::*;

fn main() -> Result<(), ApplicationError> {
    Application::new(|cx| {
        Window::new(cx, |cx| {
            Label::new(cx, "Main window content");
        })
        .title("Main");

        Window::new(cx, |cx| {
            // Secondary window content
        })
        .title("Secondary");
    })
    .run()
}

```

Windows are built into the view tree. They can access models declared above them, and are closed if their containing view is destroyed.

## Top-Level Windows or Nested Subwindows

Declare multiple top-level windows as siblings inside `Application::new()` when they should be independent. To make a window a subwindow in the view tree, declare another `Window::new()` inside the top-level window's content closure. The nested window is removed when its parent window closes.

```rust,ignore
Application::new(|cx| {
    Window::new(cx, |cx| {
        Label::new(cx, "Top-level window");

        Window::new(cx, |cx| {
            Label::new(cx, "Nested subwindow");
        })
        .title("Subwindow");
    })
    .title("Main window");

    Window::new(cx, |cx| {
        Label::new(cx, "Independent top-level window");
    })
    .title("Another main window");
})
.run()
```

Use this nesting when the subwindow should share its parent's lifetime. For modal dialogs or anchored transient surfaces, use [`Window::popup()`](popup_windows.md) instead.

A [binding view](../binding/conditional_views.md) can be used to a conditionally create windows:

```rust,ignore
Binding::new(cx, show_window, |cx| {
    if show_window.get() {
        Window::new(cx, |cx| {
            
        })
        .on_close(|cx| {
            cx.emit(AppEvent::WindowClosed);
        });
    }
});
```

Here we've used the [`on_close`](https://docs.vizia.dev/vizia_winit/window_modifiers/trait.WindowModifiers.html#tymethod.on_close) window modifier to reset the app state when the window is closed by the user.

## Starting Without a Window

With the winit backend, an application can start with no OS windows and create
them later. Set `exit_when_no_windows(false)` to keep the event loop running
when no windows exist. For example, a timer or event handler can set
`show_window` to `true` after startup:

```rust,ignore
Application::new(|cx| {
    let show_window = Signal::new(false);
    // Store show_window in a model so an event can update it later.
    Binding::new(cx, show_window, move |cx| {
        if show_window.get() {
            Window::new(cx, |cx| {
                Label::new(cx, "Opened later");
            });
        }
    });
})
.exit_when_no_windows(false)
.run()
```

See the [multiwindow headless example](https://github.com/vizia/vizia/blob/main/examples/multiwindow_headless.rs)
for a working timer-driven application. This pattern is not supported by
baseview.