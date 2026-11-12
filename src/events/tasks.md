# Running Tasks

Use the `Task` API for asynchronous work. Enable Vizia's `tokio` feature; Vizia creates and manages the runtime, so you do not need to store one yourself.

## Start a Task

`Task::new` takes a factory that returns a future whose output is `Result<T, E>`. Submit the builder with `cx.add_task(...)`. The example emits a completion event through the proxy; the model handles the event and updates the signal.

```rust,ignore
use std::time::Duration;
use vizia::prelude::*;

struct AppData {
    status: Signal<String>,
}

enum AppEvent {
    Start,
    Finished(String),
}

impl Model for AppData {
    fn event(&mut self, cx: &mut EventContext, event: &mut Event) {
        event.take(|app_event, _| match app_event {
            AppEvent::Start => {
                self.status.set("Working...".to_string());

                cx.add_task(
                    Task::new(|_| async move {
                        tokio::time::sleep(Duration::from_secs(1)).await;
                        Ok::<_, &'static str>("Task complete")
                    })
                    .on_result(|result, proxy| {
                        let message = match result {
                            TaskResult::Completed(value) => value.to_string(),
                            TaskResult::Error(error) => format!("Failed: {error}"),
                            TaskResult::Timeout => "Task timed out".to_string(),
                            TaskResult::Cancelled => "Task cancelled".to_string(),
                            TaskResult::Disconnected { .. } => "Task stopped unexpectedly".to_string(),
                        };
                        let _ = proxy.emit(AppEvent::Finished(message));
                    }),
                );
            }
            AppEvent::Finished(message) => self.status.set(message),
        });
    }
}

fn main() -> Result<(), ApplicationError> {
    Application::new(|cx| {
        Window::new(cx, |cx| {
            let status = Signal::new("Ready".to_string());
            AppData { status }.build(cx);

            Label::new(cx, status);
            Button::new(cx, |cx| Label::new(cx, "Start task"))
                .on_press(|cx| cx.emit(AppEvent::Start));
        });
    })
    .run()
}
```

The future and its output types must be `Send + 'static`. `on_result` runs with a `ContextProxy`; emit an event to update UI state rather than mutating signals from the task.

## See Also

- [Events](events.md) — handling events and updating models.
- [Task Controls](task_controls.md) — retry, timeout, and cancellation behavior.
