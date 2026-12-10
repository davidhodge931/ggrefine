# Refine plot axes and panel gridlines

A single entry point over the `axis` x `gridlines` combinations
previously exposed as sixteen separate `refine_*_*()` functions. Those
functions still exist internally (e.g. `.refine_modern_drift()`) and do
the actual work; this function just dispatches to the right one.

## Usage

``` r
refine_axis_gridlines(
  discrete = "none",
  orientation = NULL,
  axis = "modern",
  gridlines = "drift"
)
```

## Arguments

- discrete:

  Character. Which axes should be treated as discrete for refinement
  purposes: `"none"`, `"x"`, `"y"`, or `"both"`. Default `"none"`.

- orientation:

  Character. The primary axis of interest: `"x"` or `"y"`. Affects
  `axis = "modern"` and `gridlines` values `"drift"` and `"flow"`. If
  `NULL` (default), it is inferred from `discrete`: `"y"` gives `"y"`,
  otherwise `"x"`.

- axis:

  Character. One of `"modern"`, `"classic"`, `"minimal"`, or `"void"`.
  Default `"modern"`.

- gridlines:

  Character. One of `"drift"`, `"keep"`, `"flow"`, or `"drop"`. Default
  `"drift"`.

## Value

A ggplot2 theme object.

## Details

`axis` controls what happens to axis lines, ticks, text, and titles:

- classic:

  Removes ticks on discrete axes only.

- modern:

  Like `classic`, plus removes the axis line and ticks on the
  non-orientation axis.

- minimal:

  Removes all axis lines and ticks, regardless of orientation or
  discreteness.

- void:

  Like `minimal`, plus removes all axis text and titles.

`gridlines` controls what happens to panel gridlines:

- keep:

  Leaves panel gridlines unchanged.

- drift:

  Removes gridlines on the orientation axis, but only when at least one
  axis is discrete.

- flow:

  Removes gridlines on the orientation axis unconditionally.

- drop:

  Removes all panel gridlines.

## See also

The ggeasy package provides complementary functions to easily adjust
axes and gridlines among other aspects of the theme.
