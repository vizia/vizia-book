# TreeTable

`TreeTable` combines sortable table columns with expandable hierarchical rows. Each row has a stable ID and optional parent ID.

## When To Use It

Use `TreeTable` when users need to compare multiple attributes across a hierarchy, such as a resource browser with type and status columns. For large datasets, see [VirtualTreeTable](virtual_tree_table.md).

## Constructing a TreeTable

Define columns with `TreeTableColumn`. In the first column, `TreeTableFirstCell` adds indentation and the expand/collapse control before the supplied cell content. This example assumes a `Node` with a `usize` ID, optional parent ID, and name.

```rust,ignore
let columns: Signal<Vec<TreeTableColumn<Node, usize, TableHeader<String>>>> = Signal::new(vec![
    TreeTableColumn::new(
        "name",
        |cx, sort| TableHeader::new(cx, "name", "Name", sort),
        |cx, row| {
            let row: TreeTableRow<Node, usize> = row.get();
            TreeTableFirstCell::new(cx, row.clone(), move |cx, row| {
                Label::new(cx, row.row.name.clone());
            });
        },
    ),
]);

TreeTable::from_rows(
    cx,
    rows,
    columns,
    |row: &Node| row.id,
    |row: &Node| row.parent_id,
)
.expanded_row_ids(expanded_ids)
.on_row_toggle(|cx, id, expanded| {
    cx.emit(AppEvent::SetExpanded(id, expanded));
});
```

Use `TreeTable::new` to provide a row-flattening function, or `TreeTable::from_hierarchy` when the data is naturally represented by root and child ID lookup closures.

## Sorting and Selection

`TreeTable` supports the table sorting and selection controls, including `sort_state`, `sort_cycle`, `resizable_columns`, `selectable`, and `on_sort`. Expansion is controlled with `expanded_row_ids`; update it in response to `on_row_toggle`.

## Accessibility

Give every column a descriptive header and use stable row IDs. Keep hierarchy, expansion, and selection state synchronized with the model.