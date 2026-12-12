# Tray Icons

Vizia can create a system tray icon with the optional `tray` feature. A tray icon is useful for apps that should remain available after their window is hidden or closed.

## Enable the Feature

Enable `tray` on the Vizia dependency in `Cargo.toml`:

```toml
vizia = { version = "0.5", features = ["tray"] }
```

The tray integration uses the Winit backend and is not supported with `baseview`. Platform tray behavior can differ; in particular, Linux may use an appindicator backend that does not report icon click events.

## Create the Tray Icon

Create an explicit window, then configure the tray with `with_tray_icon`. The closure returns a `TrayIconBuilder`; its icon requires RGBA pixel data and dimensions.

```rust,ignore
let icon_rgba = vec![40, 120, 200, 255].repeat(16 * 16);

Application::new(|cx| {
    Window::new(cx, |cx| {
        Label::new(cx, "The app is also available from the tray.");
        Button::new(cx, |cx| Label::new(cx, "Hide"))
            .on_press(|cx| cx.emit(WindowEvent::SetVisible(false)));
    })
    .title("Tray app");
})
.with_tray_icon(move || {
    use tray_icon::menu::{IsMenuItem, Menu, MenuItem, PredefinedMenuItem};

    let show = MenuItem::with_id("show", "Show", true, None);
    let quit = MenuItem::with_id("quit", "Quit", true, None);
    let separator = PredefinedMenuItem::separator();
    let menu = Menu::new();
    menu.append_items(&[&show as &dyn IsMenuItem, &separator, &quit])
        .expect("Failed to build tray menu");

    let icon = tray_icon::Icon::from_rgba(icon_rgba, 16, 16)
        .expect("Failed to create tray icon");

    tray_icon::TrayIconBuilder::new()
        .with_menu(Box::new(menu))
        .with_tooltip("My application")
        .with_icon(icon)
})
.run()
```

## Handle Menu Events

Tray menu events are forwarded into Vizia's event tree. Handle `MenuEvent` in a model and match the IDs assigned to menu items:

```rust,ignore
event.map(|menu_event: &tray_icon::menu::MenuEvent, _| {
    match menu_event.id().0.as_str() {
        "show" => cx.emit(WindowEvent::SetVisible(true)),
        "quit" => cx.emit(WindowEvent::WindowClose),
        _ => {}
    }
});
```

For close-to-tray behavior, consume `WindowEvent::WindowClose` in a model attached to the window and emit `WindowEvent::SetVisible(false)` instead. Keep a separate quit action that allows the close event through. The full [`tray_icon` example](https://github.com/vizia/vizia/blob/main/examples/tray_icon.rs) demonstrates this pattern, icon decoding, and click handling.