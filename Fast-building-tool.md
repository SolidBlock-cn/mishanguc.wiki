Used to quickly place or remove multiple blocks. When pressing "break" button (default left mouse button), blocks on a plane in the range that match the matching rule will be removed. When pressing "use" button (default right mouse button), block on a plane in the range that matches the matching rule will be copied. If you have a block or [[Carrying Tool]] or flint and steel or a bucket in the offhand, the corresponding block of the item in your offhand will be placed, instead of copying blocks on that plane.

You can hold Shift to place or break fluids.

When holding the fast building item, you can see the outline of blocks to be broken and blocks to be placed, as a simple "preview." The outline of blocks to be placed is cyan, and the outline of blocks to be mined is red. If holding Shift, meanwhile, the outline of fluid to be placed is displayed in cyan-blue, and the outline of fluid to be mined is displaed in orange.

If the block is in the offhand, you can only place and cannot mine blocks with the tool, and only outlines of blocks to be placed will be displayed, instead of blocks to be mined.

Scroll mouse wheel while holding Shift or Alt to quickly switch matching rules. There are the following four matching rules:

- Same block state: Blocks must be identically same, including its properties. For example, oak stairs facing east only match with oak stairs facing east, instead of oak stairs facing south. The matching rule only checks block states and does not check block entities.
- Same block: Blocks must be the same but properties can be different. For example, oak stairs facing east can match with oak stairs facing south, but does not match with birch stairs.
- Same material: Blocks match as long as they are in the same material. For example, oak planks, oak stairs, birch stairs, spruce fence and so on, match, as they are in the same material. Notice that grass blocks and dirt are in different materials, even if both of them look like dirt. (Since 1.20, block materials are removed, and the decisions will be made upon blocks' sounds.)
- Any: Blocks always match.

When blocks are placed, block update is triggered, and also whether block can be placed will be checked before the placement. But the check does not include whether the room is occupied by entities. In other words, even there are entities where blocks are placed, you can also place blocks with this tool, making entities stuck inside.

This tool can be used only in Creative Mode. Non-operators cannot place and break operator blocks (such as command blocks).

The range and matching rule is defined with item component `mishanguc:fast_building_tool_data`, and its value has the following fields:
- `range`: Integer.
- `matching_rule`: The namespaced ID of matching rule.