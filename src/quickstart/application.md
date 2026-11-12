# Creating an Application

The first step to building a GUI with Vizia is to create an application. `Application::new()` creates the event loop and a [`Context`](https://docs.vizia.dev/vizia/context/struct.Context.html), but no window. Explicitly create a window with `Window::new()` and declare its views inside the window content closure.

Add the following code to the `main.rs` file, replacing the hello world code that was generated for us:

```rust,ignore
use vizia::prelude::*;

fn main() -> Result<(), ApplicationError> {
    Application::new(|cx| {
        Window::new(cx, |cx| {
            Label::new(cx, "Hello, Vizia!");
        });
    })
    .run()
}
```
The `run()` method on `Application` enters the event loop. 

We can run our application with `cargo run` in the terminal, which should result in the following:

<p align="center">
<img src="img/application.png" alt="An empty vizia application window"/>
</p>