# Performance and Diagnostics

Vizia incrementally updates layout, styles, text, and drawing. It also avoids
redrawing unaffected windows and regions. These optimizations are automatic.

## Layout Debug Overlay

Emit an environment event from a view or model to show the layout debug
overlay:

```rust,ignore
cx.emit(EnvironmentEvent::SetDebugLayout(true));
```

Send `SetDebugLayout(false)` to hide it, or use `ToggleDebugLayout` to toggle
the overlay.

## System Timings

Enable the optional `profiling` feature on the Git dependency:

```toml
vizia = { git = "https://github.com/vizia/vizia", features = ["profiling"] }
```

Start a capture, let the event loop process the work to measure, then stop
and display the result:

```rust,ignore
vizia::profiling::start_capture();
// Trigger work and allow the event loop to process it.
let capture = vizia::profiling::stop_capture();
println!("{capture}");
```

Without the feature, profiling calls are no-ops. For GPU cache configuration,
see [Window Modifiers](window_modifiers.md#gpu-resource-cache).
