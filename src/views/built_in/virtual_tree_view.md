# VirtualTreeView

`VirtualTreeView` displays expandable hierarchical rows while recycling off-screen row views. Its selection and hierarchy behavior follows [TreeView](tree_view.md).

## When To Use It

Use `VirtualTreeView` when a tree may contain enough visible rows that building every row at once would be costly. The constructor requires an `item_height` that matches the rendered row height.

## Constructing a VirtualTreeView

```rust,ignore
VirtualTreeView::from_hierarchy(
    cx,
    tree,
    28.0,
    |tree: &Tree| tree.root_ids(),
    |tree: &Tree, parent_id| tree.child_ids(*parent_id),
    |_tree: &Tree, _node_id| true,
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

The hierarchy closures provide root IDs, child IDs for each parent, and a visibility predicate. `VirtualTreeView::new` is available when you already have flat rows and want to supply a flattening function, row ID, parent ID, and item-content closure.

## State and Sizing

Keep selection and expanded IDs in model state and update them from the corresponding callbacks. Provide a stable row identity, and ensure the item height matches the actual row layout to avoid incorrect scroll positioning.

## Accessibility

Provide meaningful row labels and type-ahead text. Virtualization should not change the tree's stable IDs or the model's selection and expansion state.