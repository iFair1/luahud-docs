---
title: Layout
description: Arrange LuaHUD sections with anchors, offsets, rows, alignment, spacing, and drawing direction.
sidebar:
  order: 20
---

[Sections](/style-and-layout/sections) gives you a lot of layout options. All of them is optional.

They may look complicated, but they are easy, once you understand the logic.

## Position
A Section starts somewhere from the screen and starts drawing. It shouldn't go off the screen unless you draw too much things or use wrong offsets.


### Anchors
There are 9 anchors. Anchors decide where your section sits against.

| Anchors | Left | Center | Right |
|-|-|-|-|
| **top** | topLeft | topCenter | topRight |
| **center** | centerLeft | center | centerRight |
| **bottom** | bottomLeft | bottomCenter | bottomRight |

Different anchors may have different default values for certain options.

For example `rowAlign`'s default is the anchor's horizontal alignment (`left`,`center`, or `right`).

### Offsets

You can shift your sections with `offsetX` and `offsetY`. 

These offsets move your section **inward** from the edge, or by the specified number of pixels from the center along the relevant axis.

**Offsets** are also the only layout option for elements (all of them). Every single text, item, block, entity can have its own `offsetX` and `offsetY` value. It works by adding to the section's value, not overriding it like the most inheritable options.

<!--TODO: Make an explanation to section inherits too-->

## Rows and Elements

Sections contain **rows**, and rows contain **elements** (text, icon, texture...).

You start a new row when you do `newLine = true`, `drawln()`, or `lh.newline()`.

Most of these options are pairs as `rowSomething` (for rows) and `inlineSomething` (for elements inside rows). The job of *Something* is %90 same.

Here is a table:

| Options | Align | Direction | Gap | Spacing | Height |
|---|---|---|---|---|-|
| **row** | rowAlign | rowDirection | rowGap | rowSpacing | rowHeight |
| **element** | inlineAlign | inlineDirection | inlineGap | inlineSpacing | - |

### Align
Aligns things (wow!).

| Align | Description | Values | Defaults |
|-|-|-|-|
| rowAlign | Horizontally aligns the rows based on the longest row | `left`, `center`, `right` | Section's Horizontal Axis |
| inlineAlign | Vertically aligns the elements on a tall row | `top`, `center`, `bottom` | `center` |

### Direction
Changes the drawing order.

| Direction | Description | Values | Default |
|-|-|-|-|
| rowDirection | Changes the order of rows | `topToBottom`, `bottomToTop` | `topToBottom` |
| inlineDirection | Changes order of elements | `leftToRight`, `rightToLeft` | `leftToRight` |

### Gap
Puts gaps **without** background.
| Gap | Description | Values | Default |
|-|-|-|-
| rowGap | Puts gaps between rows | number in gui pixels | `0` |
| inlineGap | Puts gaps between inline elements | number in gui pixels | `0` |

### Spacing
Puts gaps **with** background. *(I know the naming is quite bad here)*
| Spacing | Description | Values | Default |
|-|-|-|-
| rowSpacing | Puts gaps between rows | number in gui pixels | `0` |
| inlineSpacing | Puts gaps between inline elements | number in gui pixels | `0` |

### Height
There is not an inlineHeight, because that would be strange. But `rowHeight` is actually kinda cool.

By default it's `"auto"` which makes the rowHeight dynamically change with the tallest element in the row. This way, unless a specific element offset is used, elements can never overlap.

But when you make it for example `8` (the default height of text), every row strictly follows the same height. This may feel more familiar from other HUD mods, but `"auto"` is way more useful 99% of the time, unless you want to control everything (then I recommend you to look at [Canvases](todo)).

Now continue to [Theming](/sections/theming) to actually make your HUDs look better.
