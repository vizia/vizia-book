# VirtualTreeTable

`VirtualTreeTable` combines expandable tree rows and table columns, while virtualizing rows outside the viewport. It is the large-data counterpart to [TreeTable](tree_table.md).

## When To Use It

Use `VirtualTreeTable` for large hierarchical datasets with multiple displayed attributes. Set `item_height` to the actual height of each row.

## Constructing a VirtualTreeTable

Define columns with `TreeTableColumn`. Use `TreeTableFirstCell` in the first column to render the hierarchy indentation and disclosure control. This example assumes a `Tree` whose node IDs are `usize`.

```rust,ignore
let columns: Signal<Vec<TreeTableColumn<TreeNodeRow<usize>, usize, TableHeader<String>>>> =
    Signal::new(vec![
        TreeTableColumn::new(
            "name",
            |cx, sort| TableHeader::new(cx, "name", "Name", sort),
            |cx, row| {
                let row: TreeTableRow<TreeNodeRow<usize>, usize> = row.get();
                TreeTableFirstCell::new(cx, row.clone(), move |cx, row| {
                    Label::new(cx, format!("Node {:?}", row.id));
                });
            },
        ),
    ]);

VirtualTreeTable::from_hierarchy(
    cx,
    tree,
    columns,
    30.0,
    |tree: &Tree| tree.root_ids(),
    |tree: &Tree, parent_id| tree.child_ids(*parent_id),
    |_tree: &Tree, _node_id| true,
)
.expanded_row_ids(expanded_ids)
.on_row_toggle(|cx, id, expanded| {
    cx.emit(AppEvent::SetExpanded(id, expanded));
});
```

`VirtualTreeTable::new` accepts a row-flattening function, row ID and parent ID accessors, and columns. Use `from_rows` when your input is already a flat sequence of rows.
`from_hierarchy` supplies `TreeNodeRow` values containing IDs rather than
the source nodes themselves. Look up a node's display data in the `tree`
signal using its ID, as shown in the
[complete example](https://github.com/vizia/vizia/blob/main/examples/views/virtual_tree_table.rs).

## Sorting and Selection

The view supports table options such as `sort_state`, `sort_cycle`, `resizable_columns`, `selectable`, and `on_sort`. Expansion is controlled through `expanded_row_ids` and `on_row_toggle`.

## Sizing and Accessibility

Keep the configured item height aligned with the row layout, provide descriptive column headers, and use stable row IDs so sorting, expansion, and selection remain consistent as rows are recycled.