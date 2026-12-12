# Creating an Application

The first step to building a GUI with Vizia is to create an application. `Application::new()` creates the event loop and a [`Context`](https://docs.vizia.dev/vizia/context/struct.Context.html); it does not create a window. Declare each window explicitly with `Window::new()` and build its views in that window's content closure.

```rust,ignore
use vizia::prelude::*;

fn main() -> Result<(), ApplicationError> {
    Application::new(|cx| {
        Window::new(cx, |cx| {
            // Window content goes here
        })
        .title("My Application")
        .inner_size((800, 600));
    })
    .run()
}
```

Calling `run()` enters the event loop. An application must declare at least one `Window::new()` to display a window.

## Application Modifiers

Application modifiers are chained on the `Application` builder before `run()`. They configure the event loop or application-wide behavior; window properties belong on the `Window::new()` handle.

| Modifier | Purpose |
|---|---|
| `ignore_default_theme()` | Disable Vizia's built-in theme. See [Theming](../styling/theming.md). |
| `should_poll()` | Poll the event loop continuously instead of waiting for events. |
| `on_idle(callback)` | Run a callback at the end of each event-loop iteration. Avoid continuously queuing work unless intended. |
| `exit_when_no_windows(bool)` | Control whether the application exits after all windows close; see [above](#exit-when-the-last-window-closes). |
| `with_tray_icon(callback)` | Configure a system tray icon. Requires the `tray` feature; see [Tray Icons](tray_icon.md). |

## Exit When the Last Window Closes

By default, the application exits when all windows are closed. Set `exit_when_no_windows(false)` to keep it running, for example to remain available from a [tray icon](tray_icon.md):

```rust,ignore
Application::new(|cx| {
    Window::new(cx, |cx| {
        Label::new(cx, "My application");
    });
})
.exit_when_no_windows(false)
.run()
```

With the winit backend, the event loop can also start without any OS windows
and create them later. This is windowless event-loop operation, not offscreen
rendering. See [Multiple Windows](multiple_windows.md#starting-without-a-window).

For baseview, `run()` and `open_parented()` return a `Result`; propagate or
handle window creation errors rather than assuming that a window opened.

![An empty vizia application main window](./img/application.png)


