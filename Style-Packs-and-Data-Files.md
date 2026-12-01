# Style Packs and Data Files

## Style packs

Style Grid reads styles from CSV files. It ships one small sample pack, `samples/demo.csv`, so the grid is not empty on first install. To add more, drop CSV files into ComfyUI's `user/style_grid/` folder.

- Several CSV sources load at once. The source filter shows them merged (All Sources) or one at a time.
- Do not put the same CSV file in both `user/style_grid/` and `user/style_grid/imports/`: each copy loads as a separate source, so every style appears twice.
- CSVs placed in the extension's own `data/` folder are not loaded (see Migration below).

The sample pack stays inside the extension and is read-only: Edit, Move and Delete are blocked on its styles. Duplicate a style, or create one while the samples source is active, to get an editable copy in `user/style_grid/demo.csv`.

## Where Style Grid writes data

Runtime data lives under ComfyUI's user directory (`folder_paths.get_user_directory()/style_grid`, typically `ComfyUI/user/style_grid/`), not inside the extension folder. Uninstalling or reinstalling the node through ComfyUI-Manager does not wipe it.

| Path | What it is | Safe to delete? |
|---|---|---|
| `user/style_grid/*.csv` | Your own style packs (created with New style, or by Duplicate/Move/Edit on non-protected styles) | Only if you don't need them: this is your data |
| `user/style_grid/imports/*.csv` | Packs created by Import, including restore from a backup zip | Yes |
| `user/style_grid/backups/` | Backup zips (packs, `presets.json`, `favorites.json`, `category_order.json`, optionally thumbnails), including the `_safety` snapshot written before each restore. Oldest pruned past 20 | Yes |
| `user/style_grid/presets.json` | Saved presets | Only if you don't need them |
| `user/style_grid/favorites.json` | Favorite styles, keyed by source and name | Only if you don't need them |
| `user/style_grid/category_order.json` | Sidebar category order | Yes: order falls back to defaults |
| `user/style_grid/thumbnails/` | Uploaded preview images | Yes: previews stop showing until re-uploaded |

`presets.json` is written atomically and keeps `.bak`, `.bak.2` and `.bak.3` copies next to it.

## Migration from older installs

On first startup, if `user/style_grid/` is empty and the extension still has files in its legacy `data/` folder, Style Grid copies (never moves) that content to the new location and writes a marker file. The old `data/` folder is not deleted automatically; remove it yourself once you have checked the copy.

After that, CSVs in the extension's `data/` folder are not loaded. Style Grid logs a startup warning when that folder holds CSVs that are missing from, or different to, `user/style_grid/`.
