# Presets and Backup

## Presets

Presets are saved groups of styles, shown as cards in the **Presets** view.

![Presets](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/presets.png)

- **Apply** merges a preset into your current selection. An applied preset offers **Remove**.
- The ⋯ menu on a card renames or deletes the preset.
- The last tile saves the current selection as a new preset.
- Wildcard chips, including shuffle chips, are saved in presets and restored as the same kind.

Presets are stored in `user/style_grid/presets.json`.

## Import and export

Open **⋯ More > Import / Export...** in the panel header.

![Import/Export menu](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/import-export-menu.png)

- **Export** writes styles and presets as JSON.
- **Import** accepts that JSON or a backup zip.
- Imported styles go into a new CSV under `user/style_grid/imports/`.
- A style is skipped only when it is a true duplicate: the same name and an identical prompt and negative prompt as a style already in a pack (or earlier in the same file). Skipped styles are listed. A style that shares a name but differs is imported, so re-importing your own export adds nothing.
- An imported preset replaces a preset of the same name.

## Backup and restore

Open **⋯ More > Backup & restore...**.

- The dialog lists existing snapshots and creates new ones, optionally with thumbnails.
- A snapshot is a zip under `user/style_grid/backups/` holding your packs (`user/style_grid/` and `imports/`), presets, favorites and the category order. The bundled `samples/` pack is never included.
- **Restore** shows what the snapshot will put back, writes a safety snapshot of the current state first, then replaces those files.
- The newest 20 snapshots are kept; older ones are pruned automatically.

See [[Style Packs and Data Files]] for the full list of files Style Grid writes.
