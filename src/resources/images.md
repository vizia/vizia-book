# Images

Vizia supports both raster images and SVG graphics.

## Loading and displaying raster images

Use the `Image` view to show a raster image by name. Load the image into the context first:

```rust,ignore
use vizia::prelude::*;

fn main() -> Result<(), ApplicationError> {
    Application::new(|cx| {
        cx.load_image(
            "my_image",
            include_bytes!("resources/images/photo.png"),
            ImageRetentionPolicy::DropWhenUnusedForOneFrame,
        );

        Window::new(cx, |cx| {
            Image::new(cx, "my_image");
        });
    })
    .run()
}
```

## Displaying SVG content

Use the `Svg` view to display inline SVG data:

```rust,ignore
use vizia::prelude::*;
use vizia::icons::ICON_CHECK;

Application::new(|cx| {
    Window::new(cx, |cx| {
        Svg::new(cx, ICON_CHECK);
    });
})
.run();
```

Alternatively, load arbitrary SVG bytes:

```rust,ignore
Svg::new(cx, include_bytes!("resources/logo.svg"));
```

## Using images as backgrounds

Images can also be set as a background using the `background_image` modifier or in CSS:

```rust,ignore
Element::new(cx)
    .size(Pixels(200.0))
    .background_image("my_image");
```

```css
.banner {
    background-image: url("banner.png");
    background-size: cover;
}
```

## Image retention policy

When calling `cx.load_image()`, specify how long the image stays in memory:

| Policy | Description |
|---|---|
| `DropWhenUnusedForOneFrame` | Freed on the next frame after no view references it. |
| `DropWhenNoObservers` | Freed when no views are observing the image anymore. |
| `Forever` | Kept in memory for the lifetime of the application. |

## Loading images from files at runtime

Use `cx.add_image()` to request an image by path. The built-in file loader handles local files; enable `url-loader` for HTTP(S) sources. See [Resource Loaders](resource_loaders.md) for custom sources, execution options, and loading status.

```rust,ignore
use vizia::prelude::*;

fn main() -> Result<(), ApplicationError> {
    Application::new(|cx| {
        cx.add_image(
            "app.logo",
            "assets/images/logo.png",
            ImageRetentionPolicy::DropWhenNoObservers,
            None,
        );

        Window::new(cx, |cx| {
            Image::new(cx, "app.logo");
        });
    })
    .run()
}
```

## Tips

- Use `DropWhenNoObservers` for large assets that are not always visible.
- Use stable string keys (for example, `"app.logo"`) instead of ad-hoc paths when preloading assets.
- Keep image decoding in background threads when loading from disk at runtime.
