The mod adds a series of road blocks to construct roads in your cities, which support white and yellow lines and in some cases composed lines. Road blocks include full blocks and slabs. Different from some similar mods, in this mod roads and their lines painted are in the same block, instead of being other blocks above road blocks.

Currently, road lines has the following types:

- Straight line. Includes white and yellow and includes normal, double and thick line. When placed, the line is by default through the front-back direction. If placed while sneaking, the line is through the left-right direction.
- Offset line. The line is offset compared to the central line of road blocks. When placed, the line is through the front-back direction and offset left. If placed while sneaking, the offset is to the right. "Half double lines" is also offset line with smaller offset, which equals to the place of one of the double lines. Mixed usage of double lines and half-double lines can make lane lines that indicate one-way shift.
- Right angle. The two sides of the right angle locate on the central line of the block, and the angle point locates at the center. The direction surrounded by the right angle will be closest towards your horizontal looking direction when placed. The color and type of two sides of the right angle can be same or different.
- Bevel. Similar to right angle, but connected with one 45° line.
- Offset right angle. Used to connect offset lines and non-offset lines that compose a right line. In this right angle, one side is offset while the other locates on the central line. Therefore, the point locates on one central line of the block, but not the center. When placed, the side that is more parallel to your looking direction is in the central, and the other side is offset.
- T-shaped. Connects three sides. The line part on the side can be same as or different from the main line.
- Mixed straight and bevel. Usually used where the straight line and bevel line are joined. When placed, the straight line will be parallel to your looking direction, and the direction surrounded by the bevel line will also be closest to your looking direction. The color and type of the straight line and bevel line may be different; when the colors are different, the bevel line may be above or beneath the straight line, which is dependent to the line of nearby blocks.
- Cross-shaped line.
- Automatic line. It will determine its line according to nearby blocks. Includes auto right angle and auto bevel angle, the difference of which is whether the line generated is right angle or bevel angle when only two adjacent sides have lines connected. When there is a block update nearby the auto-line road block, the line of itself will be determined and will no longer auto change. You can also click the top of auto-line block to manually trigger block update.

*In early versions, when the player stands on a road block, the speed is multiplied by 1.75. This multiplier does not "override" the Speed status effect or other attribute modifiers. To speak accurately, the speed-up exists as long as the player steps on blocks with `mishanguc:roads` block tag.* This feature has been already removed, and now there is no extra speed effect when standing on road blocks.

Snow (layers) cannot be placed on road blocks. Each road block has a corresponding slab, which has the same characteristics as their base blocks.

You can craft 9 road blocks with the following items:

- white, light gray, gray or black concrete (depending on item tag `#mishanguc:road_materials`), 1
- coal or charcoal (depending on item tag `#minecraft:coals`), 6
- flint, 2

Various road blocks can be converted to slabs in a crafting table or stonecutter.

Road blocks or slabs with white or yellow dye can be crafted into road blocks or slabs with lines.

You can clear the line of on the road blocks with a stonecutter.

All full road blocks have block and item tag `#mishanguc:road_blocks`. All road slab blocks have block and item tag `#mishanguc:road_slab`. These all full and slab blocks have block and item tag `#mishanguc:roads`. Full road blocks can be used in sulfur cubes, and the sulfur cube archetype is `slow_bouncy`.