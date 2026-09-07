The mod has some blocks that support custom colors.

The color of colored blocks obtained in creative inventory is not determined. The color of the block placed is dependent on the color of nearby blocks. If the nearby block is also with custom colors, that custom colors will be used, otherwise the map color of the nearby block will be used.

If you pick a block by pressing mouse wheel, or mining a block and collect drops, the color will be determined. The block placed will still be that color. The color of the item is determined by item component `mishanguc:color`.

You can modify block color with `/data merge block <pos> {color:<color>}`, where the value is `<color>` is the integer that corresponds to the hex from `#rrggbb`. You can also adjust block colors with a [Color Tool](#color-tool).

Colored glass, glass pane, ice and nether portal (block tag `mishanguc:tints_beacon_beams`) affect the color of beacon beams.