Copy and paste texts between blocks. Click "attack" (by default left mouse button) to copy all lines of text (for hung sign block, copy all text on one side). The copied texts are stored in the `mishanguc:texts` item component. Click "use" (by default right mouse button) to paste the texts you have copies, overriding existing texts if there are. Applicable for vanilla signs and mod signs, with some limitations:

- Vanilla signs support only 4 lines, so if you paste more than 4 lines, only the first 4 lines will be pasted.
- When cloning vanilla sign texts to a mod sign, the "color" property of the line uses the color of vanilla sign itself.
- As only one color is supported for vanilla signs, and this color can only be one of the 16 MC internal colors, some colors will be lost when cloning mod sign texts to vanilla signs. But colors defined in JSON/NBT text components will be kept.
- When cloning vanilla signs to mod signs, the color of vanilla signs will be applied to each line, and empty lines of vanilla signs will be ignored.

This tool can be crafted with papers, slime blocks and wooden sticks. The tool has durability of 1024. In non-Creative Mode, every time pasting text (even if pasted texts is the same as texts replaced), one durability will be worn. Copying text does not wear off durability.

When the tool has texts stored, the item tooltip will show the content of stored texts. The behaviour can be modified with `minecraft:tooltip_display` item component.