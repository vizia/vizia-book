# TreeView

`TreeView` presents hierarchical data as expandable rows. It supports selection, keyboard focus, type-ahead text, and optional row checks.

## When To Use It

Use `TreeView` for navigable hierarchies such as file browsers, category lists, and nested settings. For large trees, see [VirtualTreeView](virtual_tree_view.md).

## Constructing a TreeView

For flat row data with a parent ID, use `from_rows`. The item-content closure receives a memoized `TreeTableRow` containing the row data, depth, and expansion state:

```rust,ignore
TreeView::from_rows(
    cx,
    rows,
    |row: &Node| row.id,
    |row: &Node| row.parent_id,
    |cx, row| {
        Label::new(cx, row.map(|row| row.row.name.clone()));
    },
)
.selectable(Selectable::Single)
.selected_row_ids(selected_ids)
.expanded_row_ids(expanded_ids)
.on_row_select(|cx, id| cx.emit(AppEvent::SelectNode(id)))
.on_row_toggle(|cx, id, expanded| {
    cx.emit(AppEvent::SetExpanded(id, expanded));
});
```

`TreeView::new` accepts a row-flattening function. `TreeView::from_hierarchy` can instead build the flattened node rows from closures that return root IDs, child IDs, and each node's visibility.

## State and Events

Selection and expansion are controlled: provide `selected_row_ids` and `expanded_row_ids`, then update the corresponding model state in `on_row_select` and `on_row_toggle`. Common additional modifiers include `selection_follows_focus`, `type_ahead_text`, and `checked_row`.

## Accessibility

Provide meaningful row labels and type-ahead text. Keep the selected and expanded IDs synchronized with model state so keyboard navigation and displayed state agree.