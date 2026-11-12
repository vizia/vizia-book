# Resource Loaders

Vizia resolves path-based image, SVG, font, and translation requests through an ordered loader chain.

## Built-in Loaders

The file loader supports local paths and `file://` URLs. Enable `url-loader` for HTTP(S) resources:

```toml
vizia = { version = "0.4", features = ["url-loader"] }
```

With the `tokio` feature, built-in loaders can use async I/O. Otherwise file reads are synchronous and URL requests run on a worker thread. Per-request `ResourceLoadOptions` selects automatic, asynchronous, or synchronous execution.

## Request Resources

Queue requests during application setup. `add_image` returns a reactive loading-status signal; use its name with `Image::new` or CSS. Use `add_font` and `add_translation_file` for fonts and Fluent files.

```rust,ignore
let logo_status = cx.add_image(
    "app.logo",
    "resources/images/logo.png",
    ImageRetentionPolicy::DropWhenNoObservers,
    None,
);
cx.add_font("resources/fonts/ExampleSans.ttf", None);
cx.add_translation_file(
    "en-US".parse().unwrap(),
    "resources/translations/en-US/app.ftl",
    None,
);
```

`None` uses the loader's default strategy. To choose one explicitly, pass `Some(ResourceLoadOptions::asynchronous())` or `Some(ResourceLoadOptions::synchronous())`. Status values are `NotLoaded`, `Loading`, `Loaded`, and `Error`.

## Custom Loaders

Implement `ResourceLoader` for application-specific sources, then register it with `cx.add_resource_loader(...)` before queuing requests. Custom loaders are tried before built-ins. Return `true` when the request was handled, or `false` to continue the chain. Loaders can handle image, font, and translation requests; implement `status()` to report asynchronous progress.

```rust,ignore
Application::new(|cx| {
    cx.add_resource_loader(MyResourceLoader::new());

    let logo_status = cx.add_image(
        "app.logo",
        "package://images/logo.svg",
        ImageRetentionPolicy::Forever,
        None,
    );
    // Use logo_status to show loading or error feedback in the UI.
});
```

Stylesheets are loaded separately with `cx.add_stylesheet(...)`. For embedded bytes, use in-memory APIs such as `load_font_mem`; the loader chain handles path-based requests.
