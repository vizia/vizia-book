# Task Controls

Configure a task before submitting it with `cx.add_task(...)`.

## Retries and Timeouts

`.timeout(duration)` limits each attempt. `.retry(count)` retries returned errors and timed-out attempts; the total number of attempts is one plus the retry count. `.retry_delay(duration)` sets the wait between retries.

```rust,ignore
cx.add_task(
	Task::new(|_| async move {
		fetch_data().await
	})
	.timeout(Duration::from_secs(5))
	.retry(2)
	.retry_delay(Duration::from_millis(250))
	.on_result(|result, proxy| {
		// Handle the final TaskResult and emit an event through proxy.
	}),
);
```

`on_result` runs once with the final `TaskResult`: `Completed`, `Error`, `Timeout`, `Cancelled`, or `Disconnected`.

## Cancellation

`cx.add_task(...)` returns a `TaskHandle`. Call `cancel()` to request cancellation; it returns `false` if the task has already finished or was already cancelled. Cancellation is cooperative, so check the token passed to `Task::new` during long-running work:

```rust,ignore
let handle = cx.add_task(
	Task::new(|cancellation| async move {
		while !cancellation.is_cancelled() {
			do_a_chunk().await?;
		}
		Err("cancelled")
	})
	.on_result(|_, _| {}),
);

handle.cancel();
```

## Named Tasks

Use `.name(key)` for “latest wins” work. Submitting another task with the same name from the same entity requests cancellation of its previous in-flight task, which is useful for search-as-you-type requests.

```rust,ignore
cx.add_task(
	Task::new(move |_| async move { search(query).await })
		.name("search")
		.on_result(|result, proxy| {
			let _ = proxy.emit(SearchFinished(result));
		}),
);
```

The name is scoped to the entity that submits the task; tasks with the same name submitted by different views do not replace each other.
