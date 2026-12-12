# Layout

The position and size of a view is determined by its layout properties. Vizia uses a custom layout system called [morphorm](https://github.com/vizia/morphorm) which can achieve similar results to flexbox.

The following sections details the functioning of the layout system:

- [Size](./size.md)
- [Layout Type](./layout_type.md)
- [Alignment](./alignment.md)
- [Padding](./padding.md)
- [Gap](./gap.md)
- [Wrap](./wrap.md)
- [Position Type](./position_type.md)
- [Spacing](./spacing.md)
- [Constraints](./constraints.md)
- [Grid](./grid.md)

## Units

Many of the layout properties used in vizia use the `Units` type to specify their value. The `Units` type has four variants:

- Pixels
- Percentage
- Stretch
- Auto

Not all variants may have an effect on a particular property. For example, the padding properties do not use the stretch or auto variants.

### Pixels

The **pixels** variant allows space and size to be specified with a fixed number of logical pixels. The physical space or size is determined by the window scale factor:

```text
physical_pixels = logical_pixels * scale_factor
```

### Percentage

The **percentage** variant allows space and size to be specified as a fraction of the parent size: 

```text
computed_value = percentage_value * parent_size / 100.0
```

The dimension is consistent, so specifying the `left` space as a percentage will use the parent `width` to calculate the desired space.

### Stretch

The **stretch** variant allows space and size within a stack to be specified as a ratio of the remaining free space of the parent after subtracting any fixed-size space and size.

This is best understood with an example. For two views in a horizontal stack, the first with a width of stretch factor 1.0 and the second with a width of stretch factor 2.0, the first will occupy 1/3 of the horizontal free space and the second will occupy 2/3 of the horizontal free space.

### Auto

The **auto** variant is typically the default value for a layout property and has no effect. The exception to this is with the size and size constraint properties, where an auto value represents the total size of the children of a view. So for example, setting the `width` to `auto` will cause the view to 'hug' its children in the horizontal direction.

## Layout Properties

This section provides a list of the currently supported layout properties in Vizia.

| Property                     | Type                 | Initial Value     | Inherited | Animatable |
|------------------------------|----------------------|-------------------|-----------|------------|
| [`layout-type`](layout_type.md#layout-type-direction) | `LayoutType` | `column` | No | No |
| [`position-type`](position_type.md#position-type) | `PositionType` | `relative` | No | No |
| [`alignment`](alignment.md#alignment) | `Alignment` | `stretch` | No | No |
| [`direction`](layout_type.md#layout-type-direction) | `Direction` | `left-to-right` | No | No |
| [`wrap`](wrap.md#wrap) | `LayoutWrap` | `no-wrap` | No | No |
| [`grid-columns`](grid.md#defining-a-grid) | `Vec<Units>` | `-` | No | No |
| [`grid-rows`](grid.md#defining-a-grid) | `Vec<Units>` | `-` | No | No |
| [`column-start`](grid.md#placing-children) | `usize` | `0` | No | No |
| [`column-span`](grid.md#placing-children) | `usize` | `1` | No | No |
| [`row-start`](grid.md#placing-children) | `usize` | `0` | No | No |
| [`row-span`](grid.md#placing-children) | `usize` | `1` | No | No |
| [`space`](spacing.md) | shorthand | `-` | No | Yes |
| [`left`](spacing.md) | `Units` | `auto` | No | Yes |
| [`right`](spacing.md) | `Units` | `auto` | No | Yes |
| [`top`](spacing.md) | `Units` | `auto` | No | Yes |
| [`bottom`](spacing.md) | `Units` | `auto` | No | Yes |
| [`size`](size.md#size) | shorthand | `-` | No | Yes |
| [`width`](size.md#size) | `Units` | `auto` | No | Yes |
| [`height`](size.md#size) | `Units` | `auto` | No | Yes |
| [`aspect-ratio`](aspect_ratio.md#aspect-ratio) | `AspectRatio` | `auto` | No | No |
| [`min-size`](constraints.md#size-constraints) | shorthand | `-` | No | Yes |
| [`min-width`](constraints.md#size-constraints) | `Units` | `auto` | No | Yes |
| [`min-height`](constraints.md#size-constraints) | `Units` | `auto` | No | Yes |
| [`max-size`](constraints.md#size-constraints) | shorthand | `-` | No | Yes |
| [`max-width`](constraints.md#size-constraints) | `Units` | `auto` | No | Yes |
| [`max-height`](constraints.md#size-constraints) | `Units` | `auto` | No | Yes |
| [`padding`](padding.md#padding) | shorthand | `-` | No | Yes |
| [`padding-left`](padding.md#padding) | `Units` | `0px` | No | Yes |
| [`padding-right`](padding.md#padding) | `Units` | `0px` | No | Yes |
| [`padding-top`](padding.md#padding) | `Units` | `0px` | No | Yes |
| [`padding-bottom`](padding.md#padding) | `Units` | `0px` | No | Yes |
| [`gap`](gap.md#gap) | shorthand | `-` | No | Yes |
| [`horizontal-gap`](gap.md#gap) | `Units` | `0px` | No | Yes |
| [`vertical-gap`](gap.md#gap) | `Units` | `0px` | No | Yes |
| [`min-gap`](constraints.md#gap-constraints) | shorthand | `-` | No | Yes |
| [`min-horizontal-gap`](constraints.md#gap-constraints) | `Units` | `auto` | No | Yes |
| [`min-vertical-gap`](constraints.md#gap-constraints) | `Units` | `auto` | No | Yes |
| [`max-gap`](constraints.md#gap-constraints) | shorthand | `-` | No | Yes |
| [`max-horizontal-gap`](constraints.md#gap-constraints) | `Units` | `auto` | No | Yes |
| [`max-vertical-gap`](constraints.md#gap-constraints) | `Units` | `auto` | No | Yes |