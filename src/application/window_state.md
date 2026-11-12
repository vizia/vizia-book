# Saving and Restoring Window State

To restore a multi-window session, persist one record per window. The saved vector's length is the number of windows to recreate. This example saves each window's position and size when it closes, then restores the same windows on the next launch.

## Dependencies

Add serialization support to `Cargo.toml`:

```toml
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

## Window state

Window modifiers use logical pixels. The example converts Winit's physical position and size to logical pixels when saving.

```rust,ignore
use serde::{Deserialize, Serialize};
use std::{cell::RefCell, fs, rc::Rc};
use vizia::prelude::*;

#[derive(Clone, Serialize, Deserialize)]
struct WindowState {
    x: i32,
    y: i32,
    width: u32,
    height: u32,
}

fn default_windows() -> Vec<WindowState> {
    vec![
        WindowState { x: 100, y: 100, width: 800, height: 600 },
        WindowState { x: 140, y: 140, width: 800, height: 600 },
    ]
}

fn load_windows() -> Vec<WindowState> {
    fs::read_to_string("window-state.json")
        .ok()
        .and_then(|json| serde_json::from_str::<Vec<WindowState>>(&json).ok())
        .filter(|windows| !windows.is_empty())
        .unwrap_or_else(default_windows)
}

fn main() -> Result<(), ApplicationError> {
    let restored_windows = load_windows();
    let saved_windows = Rc::new(RefCell::new(restored_windows.clone()));

    Application::new(move |cx| {
        for (index, initial) in restored_windows.iter().cloned().enumerate() {
            let saved_windows = Rc::clone(&saved_windows);

            Window::new(cx, move |cx| {
                Label::new(cx, format!("Window {}", index + 1));
            })
            .title(format!("Window {}", index + 1))
            .position((initial.x, initial.y))
            .inner_size((initial.width, initial.height))
            .on_close(move |cx| {
                let Some(native) = cx.get_view::<Window>().and_then(|view| view.window.as_ref())
                else {
                    return;
                };
                let Ok(position) = native.outer_position() else {
                    return;
                };

                let scale = native.scale_factor();
                let size = native.inner_size();
                let mut windows = saved_windows.borrow_mut();
                windows[index] = WindowState {
                    x: (position.x as f64 / scale).round() as i32,
                    y: (position.y as f64 / scale).round() as i32,
                    width: (size.width as f64 / scale).round() as u32,
                    height: (size.height as f64 / scale).round() as u32,
                };

                if let Ok(json) = serde_json::to_string_pretty(&*windows) {
                    let _ = fs::write("window-state.json", json);
                }
            });
        }
    })
    .run()
}
```

Each top-level window has its own `on_close` callback. As the application closes its windows, each callback updates that window's record and writes the full vector, preserving both the geometry and window count for the next launch.

## Notes

- This example saves top-level windows declared as siblings in `Application::new()`. If using nested subwindows, save their state from the parent window's close handler before the parent closes.
- The example writes to the current working directory. Use your platform's application config directory for a real app.
- A forced process termination does not run close callbacks. Save periodically or after geometry changes if that failure mode matters.
