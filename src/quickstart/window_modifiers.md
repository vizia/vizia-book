# Modifying the Window

Declare the window explicitly with `Window::new()`, then set its properties using [window modifiers](https://docs.vizia.dev/vizia_winit/window_modifiers/trait.WindowModifiers.html) on the returned handle.


For example, the `title()` and `inner_size()` window modifiers can be used to set the title and size of the window respectively.

```rust,ignore
use vizia::prelude::*;

fn main() -> Result<(), ApplicationError> {
    Application::new(|cx| {
        Window::new(cx, |cx| {
            Label::new(cx, "Counter");
        })
        .title("Counter")
        .inner_size((400, 150));
    })
    .run()
}
```

<p align="center">
<img src="img/window_modifiers.png" alt="An empty vizia application window with a custom title and inner size"/>
</p>