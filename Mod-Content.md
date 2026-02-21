# Mod content

This mod adds a series of blocks and items.

## Blocks

### Road blocks

The mod adds a series of road blocks to construct roads in your cities, they support white and yellow lines and in some cases composed lines. Road blocks include full blocks and slabs. Different from some similar mods, in this mod roads and their lines painted are in the same block, instead of being other blocks above road blocks.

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

*In early versions, when the player stands on a road block, the speed is multiplied by 1.75. This multiplier does not "override" the Speed status effect or other attribute modifiers. To speak accurately, the speed-up exists as long as the player steps on blocks with `mishanguc:roads` tag.* This feature has been already removed, and now there is no extra speed effect when standing on road blocks.

Snow cannot be placed on road blocks. Each road block has a corresponding slab, which has the same characteristics as their base blocks.

You can craft 9 road blocks with the following items:

- white, light gray, gray or black concrete (depending on item tag `#mishanguc:road_materials`), 1
- coal or charcoal (depending on item tag `#minecraft:coals`), 6
- flint, 2

Various road blocks can be converted to slabs in a crafting table or stonecutter.

Road blocks or slabs with white or yellow dye can be crafted into road blocks or slabs with lines.

You can clear the line of on the road blocks with a stonecutter.

### Road mark blocks

Can be used to display symbols such as arrows on a block. Can be placed on a slab. Waterloggable.

Place a white dye in a stonecutter to craft.

### Light blocks

The mod adds light blocks, including full light blocks, light slab, light cover blocks, and decoration blocks. These blocks (except full blocks) are waterloggable. All blocks glow without the redstone power.

Light blocks have following colors: white, yellow, orange, green, cyan, pink, all of which provide 15-level light. Full light blocks can be crafted from glowstone dust, dye of the color, and the concrete of the color, and can be cut into light slabs, light cover blocks, and light decoration blocks in various shapes in a stonecutter. Light slabs can also be crafted in a crafting table.

Strip wall light blocks and strip wall light tubes can be placed on walls, floors or ceilings. When placed on wall, they are by default horizontal, or vertical if you are sneaking.

Corner light tubes are combinations of two strip light tubes, one on ceiling or on floor, and one on wall. A corner light tube can be crafted from two corresponding strip light tube blocks.

Column light blocks and column light tubes are one block length, can be placed horizontally or vertically, and have collision boxes.

The difference between light and light tube: light tube blocks look luminous in all parts, while light blocks display a background of gray concrete. A light can be crafted from a light tube and a gray concrete; for example, a white thick strip light can be crafted from a white thick strip light tube and a white concrete.

Besides, there are auto-connecting decoration light blocks, which are attached to block sides and can automatically connect in each direction to other light blocks (including strip light tubes, corner light tubes and other auto-connecting light tubes).

### Sign blocks

The mod adds sign blocks in various textures, all of which are waterloggable. They have two main types:

- Hung sign. Hung under the block above, with two sides where texts can be written. If it connects to solid blocks or sign bar blocks above, the sign bar will be shown. The text on the hung sign corresponds to the direction, and rotation is not yet supported. If you place blocks with NBT, you may need to make should the direction placed is the same as when you get, or the text may not show. (For instance, if you hold Ctrl and pick a hung sign block with sides facing south and north, then when placed it should be also south-north. If the block placed is with sides facing east and west, then the north and south side do not exist, so the text you saved does not show.)
- Wall sign. Placed on the surface of a block (can be side, top, bottom). Only one side can have texts. Besides, the mod also provides an invisible sign and an invisible glowing sign, which are invisible but the text on them is visible. When holding an invisible sign or invisible glowing sign, invisible signs and invisible glowing signs display outlines, and you can see them clearly.
- Standing sign. Placed on the floor (can also be hovered). Like vanilla signs, have 16 directions, but both sides can have texts (like hung signs). When placed, if a block exists beneath, the post will display. Hold Shift and click the sign (do not hold blocks in the hand) to manually trigger the display of that post.

Click the sign to edit text. For hung signs, click the side to edit texts on that side. Sign supports multiline texts. You may set the following properties for each line of text:

- Bold, italic, underline, strikethrough and obfuscation.
- Text size. The Default value depends on block. The Default text size is 6, and for full wall sign blocks (including two invisible signs) is 8.
- The offset on X, Y and Z axes. Pay attention to the Z-offset, which may move your texts out of the plane, possibly to display behind the sign (causes invisibility) or in front of the sign (midair text).
- Scale on X and Y, the effect of which adds on text size. Note that if the scale is zero, the text does not show. There is no Z-scale, as the text is within the plane. Scaling on the Z axis is meaningless.
- Rotation on X, Y and Z axes.
- Text color. You can click the button to adjust text color (only 16 vanilla colors). You can also see custom colors (see below).
- Text outline color. You click the button to set: no outline displayed, determine outline color according to text color (similar to vanilla glowing sign), select a vanilla color, or an auto glow color for vanilla colors. You can also set custom colors (see below).
- Shade. Not recommended. When multiple texts in different directions have shade on, text layers may be displayed correctly.
- Absolute mode. Lines in absolute mode will be ignored when rearranging texts.
- Horizontal and vertical alignment.

Buttons are enhanced on the sign edit screen: Click the button to adjust value; right-click the button or Shift-click to adjust in the opposite direction; click with the mouse wheel or click with Shift+Alt to return default value. Mouse wheel can also be scrolled to adjust values. Besides, hold Ctrl to adjust 8 times speed, or hold Alt to adjust 1/8 times speed.

You can set custom values for various buttons, by clicking "set custom value", then clicking the button you want to set custom value of, and type. Besides, you can also press Tab to focus on the button, then press Ctrl + E to edit custom value. If you're setting custom value for text color or outline color, you can type color name (such as `red`) or hex format, supporting the following formats: `#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`. When setting custom values for outline color, type `none` to set to not displayed, type `auto` to set to auto-decided.

> **Please note:** If the text is translucent and bolded, or the text has translucent outlines, z-fighting may happen.
>
> The opacities of outline and the text are separate. When the outline color is auto-decided, the same opacity as the text will be used. When the outline color is specified colors, it will not be affected by text opacity.
>
> Translucent texts may make anything translucent things behind the text (such as stained glass, water, cloud) disappear, so please use cautiously.

Several sign blocks can be placed connected, but the texts are not auto-connected. However, the text can exceed the area of the sign itself. For example, if you have two sign blocks placed together, and need center text on the connected sign, you may type for the left sign, set the alignment to center, and right-offset 8 units.

When adding multiple lines of text, texts are not automatically rearranged, and you may find multiple lines overlap. You can click "Adjust positions" to arrange all text lines except those in absolute mode, and text lines will be arranged according to text size. Text lines with different vertical aligning are mutually independent. Each line of text keeps a margin of 1/8 lines above and below the line. Of course, you can manually adjust the Y-offset to arrange them.

You can select multiple lines at once, by holding Ctrl or Shift and select, then you can type in multiple lines simultaneously, or set formats for multiple lines. When setting such properties like scale, size, position or rotation, if you increase or decrease values with the button, the property of each selected line will increase or decrease correspondingly. If you restore default value, or set custom value, or set other properties, the properties or all selected lines will be set to the same value.

If you have not created texts on the sign yet, you can directly add text, or just apply [sign presets](#sign-presets).

For hung signs and standing signs, if there are texts already present on the back side, you can copy from it. When copying text from the back, all X-offset and horizontal alignments will be flipped, and arrow characters (e.g. `→`) in the text will also flip. This is quite convenient when creating signs with text on both sides.

You can click "flip" when selecting one line of text. The X-offset, horizontal alignment, and arrow characters will be flipped. Click "flip" with Ctrl down to flip all lines.

Each line of text can define special content, such as:

- `-json <raw JSON>` in the text box, custom JSON text, e.g. `-json {text:"Some text", color:red, bold:true}`. The JSON parser in this mod is "lenient", so you can leave out quotation marks for keys and values.
- `-nbt <text component NBT>`, specify texts with NBT, which only supports versions 1.21.5 and above.
- `-rect <width> <height>` to make a rectangle. The size of the rectangle will be also affected by text size and X and Y scales.
- `-pattern <pattern name>` to create a pattern defined by this mod. This mod only installed pre-defined several arrow patterns. Although they can be achieved by normal texts, there are some issues: unless the player enables "force Unicode font", the up/down/left/right arrow characters (`↑↓←→`) displays one time larger than corner arrow characters (`↖↙↗↘`), and these characters are not aligned well; for example, two arrow characters are not displayed on a same horizontal baseline. In light of such issues, `-pattern <pattern name>` can be used to display patterns, which are not affected by font type and make sure strict alignment. Supported pattern names include:
    - `empty`
    - `arrow-left`, alias: `al`
    - `arrow-right`, alias: `ar`
    - `arrow-up`, alias: `arrow-top`, `au`, `at`
    - `arrow-down`, alias: `arrow-bottom`, `ad`, `ab`
    - `arrow-left-thin`
    - `arrow-right-thin`
    - `arrow-up-thin`
    - `arrow-down-thin`
    - `arrow-left-up`, alias: `arrow-left-top`, `alu`, `alt`
    - `arrow-right-up`, alias: `arrow-right-top`, `aru`, `art`
    - `arrow-left-down`, alias: `arrow-left-bottom`, `ald`, `alb`
    - `arrow-right-down`, alias: `arrow-right-bottom`, `ard`, `arb`
    - `arrow-left-turn-up`, alias: `altu`
    - `arrow-right-turn-up`, alias: `artu`
    - `arrow-left-turn-down`, alias: `altd`
    - `arrow-right-turn-down`, alias: `artd`
    - `arrow-left-right`, alias: `alr`
    - `arrow-up-down`, alias: `aud`
    - `circle-small`, alias: `small-circle`
    - `circle-medium`, alias: `medium-circle`, `circle`, `O`
    - `ban`
    - `u-turn-left-down`, alias: `u-turn-left-bottom`, `uld`, `ulb`
    - `u-turn-right-down`, alias: `u-turn-right-bottom`, `urd`, `urb`
    - `u-turn-left-up`, alias: `u-turn-right-top`, `ulu`, `ult`
    - `u-turn-right-up`, alias: `u-turn-right-top`, `uru`, `urt`
    - `cross-small`, alias: `small-scross`
    - `cross-medium`, alias: `medium-cross`, `cross`, `X`
    - `cross-large`, alias: `large-cross`
    - `square-small`, alias: `small-square`
    - `square-medium`, alias: `medium-square`, `square`
    - `square-large`, alias: `large-square`
    - `square-slant-small`, alias: `small-slant-square`
    - `square-slant-medium`, alias: `medium-slant-square`
    - `square-slant-large`, alias: `large-slant-square`
    - Note: Specifying custom patterns is not supported. To use more complicated patterns, it is recommended to use `-texture` format, or use the vanilla sprite component (example: `-nbt {sprite: xxx}`).
- `-texture <texture path>` to display a texture. The display of the texture is dependent on your resource pack. Letting servers send custom textures to client, or access network images, are not supported yet.
    - Compared to the mod, it is preferred to use sprite text component, which is more stable and supports the animated textures in the resource pack. For example: `-nbt {sprite: 'block/lava_still'}`.

About the keyboard control added in 1.19.4: Minecraft added the keyboard-only control for the sign edit screen. When you are using only keyboard, you can edit the sign text via the following methods:

- Press `Tab` to switch between text area and button area (including the text field to change custom color). Press direction keys to switch between text rows or between buttons.
    - For example, you're editing the first row. Press `Tab` to select "Bold" button, press `Enter` to switch bold, then press `right` to select "Italic" button, press `Enter` to switch italic; then, press `Tab` again to go back to text area, type anything to modify the content of text, and press direction key to switch to another row of text.
- Press `Ctrl + I/S/U/O` to fastly toggle the italic, strikethrough, underline and obfuscation. Note that pressing Ctrl + B cannot apply bold, because it conflicts with the hotkey of narrator.
- Press `Ctrl + Shift + Equal` or `Ctrl + KP_Add` to add a row. Press `Ctrl + Minus` or `Ctrl + KP_Minus` to remove that row.
- Press `Ctrl + Shift + Up/Down` to move the current line.

Click the "hide" button to hold the whole editing interface, leaving the "hide" button itself to allow you to watch the real effect. Press again to restore display. Hold Shift and click the "hide" button to enable or disable simplified ode. In simplified mode, even if there are many texts, the text editing interface will still display in a smaller area, leaving more room for displaying the actual effect while editing the text. To adjust the height of the text area, hover the mouse on the "hide" button and scroll the mouse wheel, or when the "hide" button has a focus, hold Shift and press the up/down arrow key.

Honeycomb can be used to wax signs (those in this mod only). In Creative Mode, honeycomb can remove wax on sign. Wax cannot be removed under non-Creative Mode. Waxed signs cannot be edited, nor be made glow of removed the glow.

Using glowing inc sac can make texts on signs glow. Inc sac can remove the glow on the texts. Glowing texts will be displayed on max luminance in any dim places, but the outline of texts is not affected. When the texts are black or the sign is in bright places, glowing texts may not make an obvious difference. Glowing texts also do not affect the brightness level of blocks.

For hung sign and standing sign, text glowing and waxing are handled respectively on the two sides. Under non-Creative Mode, each success operation will consume one honeycomb, inc sac or glowing inc sac.

### Handrails

Handrail blocks serve as decorations. They are one-block in height so cannot prevent mobs from passing. Handrail blocks are waterloggable.

Handrail blocks take in 5 forms:

- NORMAL. The handrail appears at the edge of a hold block. When placed, its shape direction is perpendicular to your horizontal looking direction. In other words, when you place a handrail block, it is "horizontal". Which edge will be placed on, is decided by where your crossbar hits.
- CENTER. Located at the central position of the block. In this case, the block has auto connection, which is similar to fence and glass pane. But, different from vanilla fence and glass pane, the handrail is connected to at least two directions. If there is no block nearby when placed, the handrail block will display perpendicular to your horizontal looking direction when placed. If nearby block changes, this handrail block will change as well.
- CORNER. Two "NORMAL" handrail blocks overlap. In the same space of a "NORMAL" handrail block, place a block perpendicular to it to make a corner handrail block. As this type of block is actually composed of two NORMAL handrails, when harvested, two ones are dropped.
- OUTER. Similar to "CORNER", but displays in an outer area from the handrail. In this case, the nearby perpendicular two handrails should be placed in advanced, and then place the handrail block in an appropriate position. The block drops 2 when broken. Note that in this case, its shape will not change even if nearby handrails change. If you are using handrails [with custom colors](#blocks-with-custom-colors), you can place successfully only when the color is consistent (the color of the item in hand is identical to the existing block, or when holding the item that has auto colors, the color automatically determined according to the context is identical to the existing block).
- STAIR. Placed on stairs or where stairs and floor connect. The block will automatically match the shape of stairs.

### Blocks with custom colors

The mod supports some blocks with custom colors.

The color of colored blocks obtained in creative inventory is not fixed. The color of block placed is dependent on the color of nearby blocks. If the nearby block is also with custom colors, that custom colors will be used, otherwise the map color of the nearby block will be used.

If you pick a block by pressing mouse wheel, or mining a block and collect drops, the color will be fixed. The block placed will still be that color. The color of the item is determined by item component `mishanguc:color`.

You can modify block color with `/data merge block <pos> {color:<color>}`, where the value is `<color>` is the integer that corresponds to the hex from `#rrggbb`. You can also adjust block colors with a [Color Tool](#color-tool).

Colored glass, glass pane, ice and nether portal (block tag `mishanguc:tints_beacon_beams`) affect the color of beacon beams.

## Tools

The mod adds a series of tools to assist building.

### Road connection state debug tool

Click the road block to see the line data such as direction, color and type of the road. Road connection states are mainly used for the recognition of auto-connecting road blocks. Auto connecting road blocks use these data, so if there are issues in the conversion of auto-connecting road blocks, you can use this tool to check whether the connection state of nearby blocks are consistent with what it looks like.

### ID checking tool

Click a block or entity to see the ID (including raw ID and text ID) and name of the block or entity. Holding this item will not interact of the block or entity, or destroy the block or hurt the entity. Press Shift to get the ID of fluids. Click in midair to see the ID of biome.

### Fast building tool

Used to quickly place or remove multiple blocks. When pressing "break" button (default left mouse button), blocks on a plane in the range that match the matching rule will be removed. When pressing "use" button (default right mouse button), block on a plane in the range that matches the matching rule will be copied. If you have a block or [Carrying Tool](#carrying-tool) or flint and steel or a bucket in the offhand, the corresponding block of the item in your offhand will be placed, instead of copying blocks on that plane.

When holding the fast building item, you can see the outline of blocks to be broken and blocks to be placed, as a simple "preview."

There are the following four matching rules:

- Same block state: Blocks must be identically same, including its properties. For example, oak stairs facing east only match with oak stairs facing east, instead of oak stairs facing south. The matching rule only checks block states and does not check block entities.
- Same block: Blocks must be the same but properties can be different. For example, oak stairs facing east can match with oak stairs facing south, but does not match with birch stairs.
- Same material: Blocks match as long as they are in the same material. For example, oak planks, oak stairs, birch stairs, spruce fence and so on, match, as they are in the same material. Notice that grass blocks and dirt are in different materials, even if both of them look like dirt. (Since 1.20, block materials are removed, and the decisions will be made upon blocks' sounds.)
- Any: Blocks always match.

When blocks are placed, block update is triggered, and also whether block can be placed will be checked before the placement. But the check does not include whether the room is occupied by entities. In other words, even there are entities where blocks are placed, you can also place blocks with this tool, making entities stuck inside.

You can hold Shift to place or break fluids. Scroll mouse wheel while holding Shift or Alt to quickly switch matching mode.

This tool can be used only in Creative Mode. Non-operators cannot place and break operator blocks (such as command blocks).

### Column building tool

Can be used to place a column on a specified direction. Similar to fast building tool, you can hold a block, [Carrying Tool](#carrying-tool), flint and steel or a bucket in the offhand to specify the blocks to build the column.

After placing the column, only the last placement can be undone.

You can hold Shift to place or break fluids. Scroll mouse wheel while holding Shift or Alt to adjust the size of the column, which is controlled by `mishanguc:length` item component, an integer ranging between 1 and 64.

### Rotating tool

Click a block to rotate. Hold Shift to rotate in the opposite direction. This tool can be used even in Survival Mode.

This tool has durability. In non-Creative Mode, each rotation wears off one durability. However, if the block rotates is identical to the block before rotation, durability will not be worn.

Rotating tools can be crafted with a pink dye, netherite ingots and wooden sticks.

Notice: Since 0.1.7, block entities cannot be rotated, but texts on hung sign blocks correspond to directions when stored in NBT data. Therefore, for versions above 1.17, when rotating hung sign blocks, texts will disappear, and when rotating again, texts may display at the former positions, instead of rotated 180°. This issue cannot be fixed yet, but you can manually handle it with the [text copy tool](#text-copy-tool). In 1.16.5, as block entities can be rotated, texts on hung sign blocks can be normally rotated.

Non-operators cannot modify operator blocks (such as command blocks) with this tool.

### Mirroring tool

Click the block to mirror/flip it in the direction clicked. For example, there's a stairs block facing east; click the east or west side to make it west-facing, and clicking the south or north side has no effect, as it is symmetrical in south-north axis. This tool can be used in Survival Mode. When clicking the top or bottom of the block, the mirroring direction will be determined from the player's facing.

This tool has durability. In non-Creative Mode, each mirroring wears off one durability. However, if the mirrored block is identical to the block before mirroring, the durability will not be worn.

Mirroring tools can be crafted from cyan dye, lime dye, netherite ingots and wooden sticks.

Notice: same as rotating tools, the tool cannot mirror block entities since 1.17. Therefore, when you use mirroring tools on hung sign blocks, texts will not change.

Non-operators cannot modify operator blocks (such as command blocks) with this tool.

### Slab tool

It can be used to break the half of a double slab block. For example, holding this tool and breaking to the top half of a double birch slab block, the top half will be broken and one birch slab is dropped, leaving the bottom half of birch slab, instead of breaking the whole block and dropping two slab blocks.

Since Minecraft 1.17, it can convert blocks *that have* slabs (only vanilla blocks and blocks in this mod, not including blocks in other mods) to a corresponding slab. For example, breaking an oak planks block can turn it into an oak slab. This future is not supported in Minecraft 1.16.5.

This tool can be crafted from shears, stone (not cobblestone) and sticks. Notice that this tool cannot be effective like pickaxes or axes.

### Force placing tool

Can be used to force placing or break a block without causing block updates. Whether the block can be placed will not be checked. If another block already exists where the block will be placed, the already-existing block will be replaced. This tool can make floating attaching blocks that should not have been successful usually (for example, placing a flower on stone or in midair). When holding this tool, the outline of the block to be broken and the block to be placed is displayed.

When placing blocks, the block clicked will be copied, but if you have a block or Carrying Tool on your offhand, that block will be placed instead. When holding Shift, you can place and destroy fluid (water or lava). Both placing and destroying fluid prevents the fluid from flowing.

You can also remove entities with this tool, without having animation of entities hurt, or any side effect. For example, removing villagers does not cause them to raise price; removing slimes does not make them divide. This tool can remove wardens climbing out, or even kill Creative Mode players. You can also remove a Creaking generated by a Creaking Heart, but that Creaking may be regenerated soon.

This tool can be used by only Creative Mode players by default. Game rules can define which players can use it. Note: even if non-operators using this item can still place or break command blocks, so if the server uses command blocks, operators may need to set game rules to prevent non-operators from using this item, avoiding Creative Mode players to modify command bocks with this item.

### Block state tool

Click a block to see its block state properties (not including its NBT data). When holding Shift, the fluid state property and fluid level is also displayed. This process is executed on the client side only.

This tool can't be crafted, but can be used in Survival Mode.

### Data tag tool

Click a block entity or entity to see all of its NBT data tags.

Notice NBT data may differ between client and server (including in single-player mode). For example, a chest is always empty on the client side. This tool queries the server data of block entity or entity.

This tool can't be crafted, but can be used in Survival Mode.

### Text copy tool

Copy and paste texts between blocks. Click "attack" (by default left mouse button) to copy all lines of text (for hung sign block, copy all text on one side). Click "use" (by default right mouse button) to paste the texts you have copies, overriding existing texts if there are. Applicable for vanilla signs and mod signs, with some limitations:

- Vanilla signs support only 4 lines, so if you paste more than 4 lines, only the first 4 lines will be pasted.
- When cloning vanilla sign texts to a mod sign, the "color" property of the line uses the color of vanilla sign itself.
- As only one color is supported for vanilla signs, and this color can only be one of the 16 MC internal colors, some colors will be lost when cloning mod sign texts to vanilla signs. But colors defined in JSON texts will be kept.
- When cloning vanilla signs to mod signs, the color of vanilla signs will be applied to each line, and empty lines of vanilla signs will be ignored.

This tool can be crafted with papers, slime blocks and wooden sticks. The tool has durability. In non-Creative Mode, every time pasting text (even if pasted texts is the same as texts replaced), one durability will be worn. Copying text does not wear off durability.

### Explosion tool

Explosion tool can be obtained only in Creative Mode. There are multiple properties predefined in the creative inventory.

When holding this item, clicking "use" button (by default the right mouse button) to any block within 64 meters will cause an explosion. The properties like power and type of the explosion depend on the item property. Explosion irritates nearby entities, causing villagers to raise price or wolves to be hostile to you, but if you explode while sneaking, they will not be irritated. Besides, even in Survival Mode, the explosion will not hurt players causing it; in other words, players are immune to explosions caused by themselves.

This item has the following properties (controlled by item component `mishanguc:explosion_tool_data`:

- Power, or range of the explosion, 4 by default. Hold Shift or Alt and scroll mouse wheel to adjust explosion power, which is ranging from -128 to 128 in Creative Mode, or from 0 to 64 in other modes. Zero-power explosions have no effect. Negative-power explosions will not destroy blocks, but can spread entities out and even irritate them, but will not actually hurt them or heal them.
- Whether to create fire, false by default. If true, the explosion will be similar to explosion of beds or respawn anchors. If the explosion creates fire, the fire can be created even if the explosion type is "none".
- Explosion type, which can be "keep", "destroy", "destroy with decay" or "trigger block", and the default is "destroy".
    - "Destroy" is similar to TNT explosion in default situations. All affected blocks drop at the chance of 100%, and experience orbs may be generated.
    - "Destroy with decay" explosion only drops blocks at a small chance, and the larger power of explosion, the small chance of drops. For example, if there is an explosion with power 32, type "destroy with decay", the destroyed blocks can drop at the chance of 1/32. Some rare blocks can guarantee 100% dropping, which subject to their loot tables.
    - The "keep" explosions will not affect blocks, but can still hurt entities.
    - "Trigger block" is the behavior of wind charge.

The block can be used in Survival mode, wearing off its durability. Degree of durability worn in each explosion depends on its explosion power. Using negative-power explosion tools can restore durability, though the explosion power cannot be adjusted to negative in Survival Mode.

If explosion tool is used in Creative Mode, no block is dropped regardless of its explosion type and the `doTileDrops` game rule.

This tool can be used in dispensers. When a dispenser with an explosion tool installed is triggered, if there is some blocking of blocks or entities (except sneaking entities) in the area of 64 meters in front, explosion is caused at the blocking. Blocks and entities with empty collision box (such as torch, marker armor stands, dropped items) and spectator players will not be treated as blocking. When exploded with the dispenser, item durability is worn, no players is immune to it, and no entities will not be irritated.

To avoid abusing of this mod, operators may set game rules to set only which players are allowed to use this item (by default, all players can use). For example, `/gamerule mishanguc:explosion_tool_access OP_ONLY` to allow only operators to use this item. This will cause item cannot be used in dispensers.

### Omnipotent tool

This tool has infinite durability, mining speed, attacking hurt and attack speed.

In Survival Mode, this tool can be used to mine any block instantly (of cause, bedrock cannot be mined), and the mining is always seen as effective, dropping items the same as what would be dropped when mined by effective tools, and can be also affected by enchantments such as Silk Touch and Fortune.

When attacking entities, they will be definitely slain. Compared to force placing tool, the omnipotent tool *kills* entities instead of *removing* entities, so it can normally irritate entities or make slimes divide, and cannot kill wardens climbing out.

Clicking "use" button (default right mouse button) can heal an entity totally.

Similar to netherite tools, this tool is totally fireproof when dropped.

### Color tool

Left-click to record a color into this item from a block, and right-click a block to apply the color on it.

When left-clicking to record the color of the block, if the picked block is not a custom-colored block, the color will be its map color, which may differ from what it looks, for example, glass is black.

Right-click on a customizable colored block to set its color. If the block is not customizable colored, but has a corresponding custom-colored block in this mod (e.g., stone → colored stone), the block will be converted. When converting to custom-colored blocks, the initial color will be the map color of the original block, so it is normal its color differs from the color presented in custom-colored blocks.

Color tools can have different opacities, color mixture type, and modification amount.

The opacity is controlled by component `mishanguc:opacity`, where the type is float. Provided in the creative inventory are tools with opacity 0.5, 0.25 and 0.1 with the `normal` color mixture type.

The color mixture type is controlled by component `mishanguc:color_mixture_type`, and supports the following values:

- `normal` (default): Normally changes block color.
- `random`: Randomly sets block color.
- `invert`: Sets block color to an opposite color.
- `hue`: Set the hue of block color to the hue of a specified color, and saturation and luminosity remains.
- `hue_and_saturation`: Set the hue and saturation of block color to hue and saturation of a specified color, and luminosity remains.
- `hue_rotate`: Rotates the hue of block color. When using while holding Shift, the rotation will be in an opposite direction.
- `saturation_change`: Increases the saturation of block color. When using while holding Shift, the saturation will be decreased.
- `brightness_change`: Increases the luminosity of block color. When using while holding Shift, the luminosity will be decreased.

In the inventory, except for `normal` which provides multiple tools with different opacity, each of the above provides one tool.

Amount of modification applied to color is controlled by component `mishanguc:color_change_amount`, where the type is float, and is used to specify the amount of modification to hue, saturation or luminosity. In the items in creative inventory, hue rotation amount is 1/24 by default, and saturation and luminosity's modification amount is 0.1 by default.

> **Note:** If you decrease the saturation to 0 (gray) with color tool that modifies saturation, or change the luminosity to 0 (black) or 1 (white) with color tool that modifies luminosity, then the color's hue will be 0 or 1 (red), and saturation will be 0. For example, if you decrease the saturation to 0, and then increase it, it will only be red. If you change luminosity to 0 or 1 and then increase or decrease it, it will be only gray.

The item can be used in Survival Mode, each usage wears off one durability. Picking color does not wear off durability.

### Road tool

Road tool is mainly applied on [road blocks](#road-blocks). Left-click to remove lines and right-click to convert to auto-line road blocks or slabs.

The item can be used in Survival Mode. Each clearing or drawing line wears one durability.

### Tp tool

Use this item to teleport to any place, no more than 256 blocks far. Note that you may be crushed into a block after teleporting. Each usage of this item wears off durability, and the number of durability worn depends on the distance teleported.

### Growth tool

Use this tool to adjust the growing state of nearby crops and mobs. Crops, baby animals and baby monsters instantly mature, slimes and magma cubes become large. Hold Shift to realize opposite effects: crops come back to initial stages, and animals and monsters become babies, and slimes and magma cubes become small. Each time used, the effect for each block or entity wears one durability.

Can be used in a dispenser.

### Carrying tool

Carrying tool can directly pick a block or entity, and place or throw it anywhere.

Left-click a block or entity to pick it, storing all data in the item. For each item, each time only one block or entity can be picked. In Survival Mode, if a carrying tool has already picked a block or entity, you cannot pick other blocks or entities before releasing (placing or throwing) it. In Creative Mode, you can continue picking another block or entity, overriding existing one.

Right-click on a block to place the block or entity you picked. Right-click in the midair to throw it. After releasing the block or entity you picked, you can pick other blocks or entities. In Creative Mode, one block or entity can be placed or throw multiple times, which means duplicating it.

All block states and block entity data or entity data of what placed or thrown will be restored as is. When throwing blocks, they may hit entities and cause harms, or drop as a result of failure of landing normally.

By default, all players can use this item without wearing durability. Non-operators are not allowed to carry operators such as command blocks. If needed, operators may set game rules to limit players that have access to it. For example. `/gamerule mishanguc:carrying_tool_access CREATIVE_ONLY` to allow only Creative Mode players to use this item.

### Ice snow tool

You can cover a specific range after using, water being frozen, snow particles generated. When used while sneaking, all snow and ice in the range smelt, spawning smoke particles.

When holding Ice Snow Tool, holding Shift or Alt and scrolling mouse wheel can adjust strength. The higher the strength, the larger the range in which ice and snow generated. The strength is controlled by item component `mishanguc:strength`, and its type is integer.

Durability decreases after using unless in Creative Mode. The decrease amount relates to the strength.

Can be used in the dispenser.

## Game rules

The mod adds the following game rules:

- `mishanguc:force_placing_tool_access`: by default `CREATIVE_ONLY`. Determines which players can use [Force Placing Tool](#force-placing-tool).
- `mishanguc:carrying_tool_access`: by default `ALL`. Determines which players can use [Carrying Tool](#carrying-tool).
- `mishanguc:explosion_tool_access`: by default `ALL`. Determines which players can use [Explosion Tool](#explosion-tool).

The accepted values are `ALL`, `OP_ONLY`, `CREATIVE_ONLY` and `CREATIVE_OP_ONLY`. Server operators can appropriately modify the users' access to these items to avoid abusing.

## Sign presets

When editing the sign texts, if no text is added, all available presets will be displayed. There are currently 6 builtin sign presets:

- left arrow + 1 line of text (`left_arrow_one_line`)
- 1 line of text (`one_line`)
- right arrow + 1 line of text (`right_arrow_one_line`)
- left arrow + 2 lines of text (`left_arrow_two_lines`)
- 2 lines of text (`two_lines`)
- right arrow + 2 lines of text (`right_arrow_two_lines`)
- The "two lines of text" in the presets above, are one line with size 6, and one line with size 3. The arrows can be used in direction indicates such as subway.
  The sign presets (excluding builtin) are store in `configs/mishanguc_sign_presets/<id>.json`, while "id" is anything that can be used as a filename, can contain Chinese, but cannot contain some special characters, and does not support subfolders. Each file is a `json` format, and supports the following fields:
- `order`: Integer, optional, by default 0. Used to control the order when displaying sign presets. The lower value, the higher priority. The order of the six builtin presets are respectively integers from -6 to -1.
- `name`: Text component. Optional. The display name of the preset in the interface. If not specified, the translation key `signPreset.mishanguc.<id>.name` will be used, and the id will be displayed directly as a fallback if the translation key does not exist.
- `description`: Text component. Optional. The description of the preset. In the sign edit screen, when the cursor is hovered on the button, of the button gets focus, the description will be displayed if it exists.
- `text_contexts`: The text list. Required. The format of each format is equivalent to the format of each text in the sign.
- `initial_focus`: Integer. Optional. By default, 0. This value indicates which line of text will be automatically selected when the preset is applied. For example, if the value of `initial_focus` is 2, upon applying the preset the third line of text will be automatically selected. The value of this field must be lower than the amount of elements of text list, but when the text list is empty (amount is 0), this value can be 0.
  Added corresponding commands to handle sign presets. All commands are executed on the client side, not the server side, and it takes affect immediately after execution and relevant files will be updated. All IO operations of files will be executed on a separate thread.
- `/mishanguc:signpreset path`: Show the path where the sign presets are stored. When the path exist, click the relevant message to show in Explorer.
- `/mishanguc:signpreset list`: Show a list of all current presets.
- `/mishanguc:signpreset reload`: Reload sign presets from the disk. Note: `/reload` command will not reload sign presets.
- `/mishanguc:signpreset save <id> [args]`: Store the sign presets. When executing, you need to locate your crosshair on a sign block of Mishang Urban Construction mod. You can specify some extra arguments (`[args]`), in the NBT object format, supporting the following fields:
    - `force`: False by default. If true, when the sign preset file of the same name exist, or when the builtin preset exists with the same name, it will still normally saved. If false, the command will noe execute. Besides, when the sign text is empty (no a single line), if `force` is false, the command will also not be executed.
    - `order`: Integer.
    - `initial_focus`: Integer.
    - `name`: Text component.
    - `description`: Text component.
- `/mishanguc:signpreset delete <id>`: Delete a sign preset. If deleting a non-builtin sign preset, the file `<id>.json` will be tried to delete. If deleting a builtin sign preset, the file `<id>.json` will be created with an empty JSON, marking this builtin sign preset not to be loaded.
- `/mishanguc:signpreset reset <id>`: Reset a sign preset. For non-builtin sign presets, it will be delected (equivalent to `/mishanguc:signpreset delete <id>` command). For builtin sign presets, no matter it is overridden or marked no to load, the file `<id>.json` will be deleted to restore the builtin sign preset.
- `/mishanguc:signpreset reset`: Reset all sign presets, and restore all builtin sign presets. All JSON files in `config/mishanguc_sign_presets` will be deleted.
- Note: All presets will be automatically adjusted position when applied, even if not adjusted when saving. If you do not need to adjust, please set the relevant text lines to absolute mode.
- The size of builtin sign presets is now 6 and 3 (for two lines) for all blocks. Formerly, the size of builtin sign presets is 8 and 4 for full wall sign blocks; note that the default text size will still depend on the sign itself, and for full wall sign the default text size is 8 and for other blocks it is 6.