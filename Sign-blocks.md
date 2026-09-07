The mod adds sign blocks in various textures, all of which are waterloggable. They have three main types:

- Hung sign. Hung under the block above, with two sides where texts can be written. If it connects to solid blocks or sign bar blocks above, the sign bar will be shown. The text on the hung sign corresponds to the direction, and rotation is not yet supported. If you place blocks with NBT, you may need to make should the direction placed is the same as when you get, or the text may not show. (For instance, if you hold Ctrl and pick a hung sign block with sides facing south and north, then when placed it should be also south-north. If the block placed is with sides facing east and west, then the north and south side do not exist, so the text you saved does not show.)
- Wall sign. Placed on the surface of a block (can be side, top, bottom). Only one side can have texts. Besides, the mod also provides an invisible sign and an invisible glowing sign, which are invisible but the text on them is visible. When holding an invisible sign or invisible glowing sign, invisible signs and invisible glowing signs display outlines, and you can see them clearly.
- Standing sign. Usually placed on the ground or on the sign bar (will not drop when hovered). Like vanilla signs, have 16 directions, and both sides can have texts (including old versions). When placed, if a block exists beneath, the post will display. Hold Shift and click the sign (do not hold blocks in the hand) to manually trigger the display of that post.

Click the sign to edit text. For hung signs, click the side to edit texts on that side. Signs support multiline texts. This mod provide a specific sign edit screen. You may set the following properties for each line of text:

- Bold, italic, underline, strikethrough and obfuscation.
- Text size. The Default value depends on block. The Default text size is 6, and for full wall sign blocks (including two invisible signs) is 8.
- The offset on X, Y and Z axes. Pay attention to the Z-offset, which may move your texts out of the plane where the surface of the sign is, possibly to display behind the sign (causes invisibility) or in front of the sign (mid-air text).
- Scale on X and Y, the effect of which adds on text size. Note that if the scale is zero, the text does not show. There is no Z-scale, as the text is within the plane. Scaling on the Z axis is meaningless.
- Rotation on X, Y and Z axes.
- Text color. You can click the button to adjust text color (only 16 vanilla colors). You can also see custom colors (see below).
- Text outline color. You click the button to set: no outline displayed, determine outline color according to text color (similar to vanilla glowing sign), select a vanilla color, or an auto glow color for vanilla colors. You can also set custom colors (see below).
- Shade. In old versions, when multiple texts in different directions have shade on, text layers may be displayed correctly.
- Absolute mode. Lines in absolute mode will be ignored when rearranging texts.
- Horizontal and vertical alignment.

Buttons are enhanced on the sign edit screen: Click the button to adjust the number value; right-click the button or Shift-click to adjust in the opposite direction; click with the mouse wheel or click with Shift+Alt to restore the default value. The mouse wheel can also be scrolled to adjust values. Besides, hold Ctrl to adjust 8 times speed, or hold Alt to adjust 1/8 times speed.

You can set custom values for various buttons, by clicking "set custom value", and then clicking the button you want to set custom value of, and type the value. Besides, you can also press Tab to focus on the button, then press Ctrl + E to edit custom value. If you're setting custom value for text color or outline color, you can type color name (such as `red`) or hex format, supporting the following formats: `#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`. When setting custom values for outline color, type `none` to set to not displayed, type `auto` to set to auto-decided.

> **Please note:** If the text is translucent and bolded, or the text has translucent outlines, z-fighting may happen.
>
> The opacities of outline and the text are separate. When the outline color is auto-decided, the same opacity as that of the text will be used. When the outline color is a specified color, it will not be affected by the text opacity.
>
> Translucent texts may make anything translucent things behind the text (such as stained glass, water, cloud) disappear, so please use cautiously.

Several sign blocks can be placed connected, but the texts are not auto-connected. However, the text can exceed the area of the sign itself. For example, if you have two sign blocks placed together, and need a center text on the connected signs, you may type for the left sign, set the alignment to center, and right-offset 8 units.

When adding multiple lines of text, texts are not automatically rearranged, and you may find multiple lines overlap. You can click "Adjust positions" to arrange all text lines except those in absolute mode, and text lines will be arranged according to text size. Text lines with different vertical alignments are mutually independent. Each line of text keeps a margin of 1/8 lines above and below the line. Of course, you can manually adjust the Y-offset to arrange them.

You can select multiple lines at once, by holding Ctrl or Shift and select, then you can type in multiple lines simultaneously, or set formats for multiple lines. When setting such properties like scale, size, position or rotation, if you increase or decrease values with the button, the property of each selected line will increase or decrease correspondingly. If you restore default value, or set custom value, or set other properties, the properties or all selected lines will be set to the same value.

If you have not created texts on the sign yet, you can directly add text, or just apply [sign presets](#sign-presets).

For hung signs and standing signs, if there are texts already present on the back side, you can copy from it. When copying text from the back, all X-offset and horizontal alignments will be flipped, and arrow characters (e.g. `→`) in the text will also flip. This is quite convenient when creating direction signs with text on both sides.

You can click "flip" when selecting one line of text. The X-offset, horizontal alignment, and arrow characters will be flipped. Click "flip" with Ctrl down to flip all lines.

Each line of text can define special content, such as:

- `-json <text component JSON>`, custom JSON text, e.g. `-json {text:"Some text", color:red, bold:true}`. The JSON parser in this mod is "lenient", so you can leave out quotation marks for keys and values.
- `-nbt <text component NBT>`, specify texts with NBT, which only supports versions 1.21.5 and above.
- `-rect <width> <height>` to make a rectangle in arbitrary size. The size of the rectangle will be also affected by text size and X and Y scales.
- `-pattern <pattern name>` to create a pattern defined by this mod. Although arrow patterns can be achieved by normal texts, there are some issues: unless the player enables "force Unicode font", the up/down/left/right arrow characters (`↑↓←→`) displays one time larger than corner arrow characters (`↖↙↗↘`), and these characters are not aligned well; for example, two arrow characters are not displayed on a same horizontal baseline. In light of such issues, `-pattern <pattern name>` can be used to display patterns, which are not affected by font type and make sure strict alignment. Supported pattern names include:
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
    - `u-turn-left-up`, alias: `u-turn-left-top`, `ulu`, `ult`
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

About the keyboard control added in 1.19.4: Minecraft 1.19.4 added the keyboard-only control for screen components, and the mod made it suitable in the mod. When you are using only keyboard, you can edit the sign text via the following methods:

- Press `Ctrl + I/S/U/O` to fastly toggle the italic, strikethrough, underline and obfuscation. Note that pressing Ctrl + B cannot apply bold, because it conflicts with the hotkey of narrator.
- Press `Ctrl + Shift + Equal` or `Ctrl + KP_Add` to add a row. Press `Ctrl + Minus` or `Ctrl + KP_Minus` to remove that row.
- Press `Ctrl + Shift + Up/Down` to move the current line.

Click the "hide" button to hide the whole editing interface, leaving the "hide" button itself to allow you to watch the real effect. Press again to restore display. Hold Shift and click the "hide" button to enable or disable simplified ode. In simplified mode, even if there are many texts, the text editing interface will still display in a smaller area, leaving more room for displaying the actual effect while editing the text. To adjust the height of the text area, hover the mouse on the "hide" button and scroll the mouse wheel, or when the "hide" button has a focus, hold Shift and press the up/down arrow key.

Honeycombs can be used to wax signs (those in this mod only). In Creative Mode, honeycomb can remove wax on sign. Wax cannot be removed in non-Creative modes. Waxed signs cannot be edited, nor be made glow of removed the glow.

Using glowing inc sac can make texts on signs glow. Inc sac can remove the glow on the texts. Glowing texts will be displayed on max luminance in any dim places, but the outline of texts is not affected. When the texts are black or the sign is in bright places, glowing texts may not make an obvious difference. Glowing texts also do not affect the brightness level of blocks.

For hung sign and standing sign, text glowing and waxing are handled respectively on the two sides. In non-Creative modes, each success operation will consume one honeycomb, inc sac or glowing inc sac.