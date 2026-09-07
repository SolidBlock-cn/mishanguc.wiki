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