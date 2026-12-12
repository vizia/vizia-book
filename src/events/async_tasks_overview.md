# Async Tasks

Vizia's `Task` API runs asynchronous work on its managed Tokio runtime and reports completion through a `ContextProxy`. Use it for I/O or other work that should not block the UI. Enable the `tokio` feature on the Vizia dependency; you do not need to create a runtime yourself.

```toml
vizia = { git = "https://github.com/vizia/vizia", features = ["tokio"] }
```

A task is created with `Task::new`, optionally configured, and submitted with `cx.add_task(...)`. Completion callbacks should emit events through the proxy so models can update UI state on the main thread.

- [Running Tasks](tasks.md) — start a task and handle its result.
- [Task Controls](task_controls.md) — configure retries and timeouts, cancel work, or replace it with a named task.

For asynchronous loading of Vizia images, fonts, or translations, see [Resource Loaders](../resources/resource_loaders.md).

For work on a separate thread without a managed task, `cx.spawn` provides a
`ContextProxy`. Its `emit` and `emit_to` methods send `Send` event payloads
back to the UI and return errors if forwarding is unsupported or the event
loop has closed:

```rust,ignore
cx.spawn(|proxy| {
    if let Err(error) = proxy.emit(AppEvent::WorkFinished) {
        eprintln!("Could not send result: {error}");
    }
});
```
