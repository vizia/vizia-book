# TabList

`TabList` displays a scrollable strip of tabs without managing their panels.
Use it when the application controls both the selected tab and the content
shown elsewhere.

```rust,ignore
let tabs = Signal::new(vec!["Overview", "Files"]);
let selected = Signal::new(0usize);

TabList::new(cx, tabs, |cx, index, item, is_selected| {
    Tab::new(cx, index, item, is_selected)
})
.selection(selected)
.on_select(move |_, index| selected.set(index));
```

Use `.vertical(true)` for a vertical strip. A tab built with
`Tab::new(...).on_close(...)` can show a close button; `TabList::on_close`
receives close requests with the tab index. The application is responsible
for removing the tab and adjusting its selection. See the
[tab-list example](https://github.com/vizia/vizia/blob/main/examples/views/tab_list.rs)
for close handling.

For a combined tab strip and panels, see [TabView](tabview.md).
