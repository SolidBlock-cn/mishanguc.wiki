The mod has some blocks that support custom colors.

The color of colored blocks obtained in creative inventory is not determined. The color of the block placed is dependent on the color of nearby blocks. If the nearby block is also with custom colors, that custom colors will be used, otherwise the map color of the nearby block will be used. When displayed in the inventory or in sulfur cubes, the color change dynamically.

If you pick a block by pressing mouse wheel, or mining a block and collect drops, the color will be determined. The block placed will still be that color. The color of the item is determined by item component `mishanguc:color`. When displayed in the inventory of sulfur cubes, the color is also used.

You can modify block color with `/data merge block <pos> {color:<color>}`, where the value is `<color>` is the integer that corresponds to the hex from `#rrggbb`. You can also adjust block colors with a [[Color Tool]].

Colored glass, glass pane, ice and nether portal (block tag `mishanguc:tints_beacon_beams`) affect the color of beacon beams.

This mod also has 4 custom colored pure blocks: pure block, pure light, pure block without shade, pure light withou shade. The strength of these blocks is 0.2. Two pure lights provide the light level of 15. Two blocks without shader will not have ambient occlusion (the effect may not be obvious when shader is enabled).

The sulfur cube archetypes of all custom colored blocks are identical to corresponding vanilla blocks. For example, the sulfur cube archetype of custom colored planks is `boundcy, the sulfur cube archetype of custom colored concrete is `slow_bouncy`, and custom colored glass cannot be used in sulfur cubes. The sulfur cube archetype of pure light blocks is `regular`.