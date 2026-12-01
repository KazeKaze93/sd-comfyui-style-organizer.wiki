# Working with Styles

## Header

The header is one row: source filter, search, the **Grid / Gallery** toggle, **Clear prompts and selection**, **New style** (needs a writable CSV source), **⋯ More** (Import / Export..., Backup & restore...), fullscreen and close. Toolbar tooltips open on hover or Tab focus.

**Clear prompts and selection** empties both text fields of the node (`text` and `negative_text`) completely, including text you typed yourself, and clears the selection, the active wildcards and the applied-styles record.

The **source filter** shows all CSV sources merged (All Sources) or one CSV file.

## Search and views

Search suggests matches as you type. When nothing matches, or a view is empty (no favorites, no presets, no styles yet), the grid says why and offers the next step, such as clearing the search, showing all categories or importing a CSV.

![Search autocomplete](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/search-autocomplete.png)

- **Grid** keeps each tile one line high. A long name is cut with an ellipsis; hovering the tile, or reaching it with Tab or the arrow keys, shows the whole name on top of its neighbours without moving the grid. Clicks and right-clicks still go to the tile underneath.
- **Gallery** shows each style's preview image. In the gallery, ★ and ⋯ appear on a tile on hover. The gallery does not expand tiles.
- **Fullscreen** helps with large packs.

![Expanded tile name](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/tile-expand.png)

![Gallery view](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/gallery-view.png)

Selected tiles are highlighted and favorite styles show a star.

## Style card menu

Right-click a style card (or focus it and press Shift+F10) for: Select/Deselect, Add/Remove favorites, Copy prompt, Edit..., Duplicate, Move to category..., Upload preview..., Remove preview (when one exists) and Delete... . **Delete** asks for confirmation first.

![Style card context menu](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/style-card-context-menu.png)

- **Edit** changes the category, name, prompt, negative prompt, description and its **Works with** chips. A new name renames the CSV row in its own file; the preview, favorites and presets follow. If the style is applied on the node, the node text is updated to the saved version.
- **Move to category** offers the existing categories.
- **Duplicate** works on any style.
- **New style** (header) creates a style in a writable CSV source.

![Edit dialog](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/edit-dialog.png)

![Move to category](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/move-category-dialog.png)

### Read-only sample pack

Styles from the bundled `samples/` pack cannot be edited, moved or deleted. Duplicating one writes the copy to `user/style_grid/<same file>` and switches the source filter there; **New style** while the samples source is active does the same.

![Read-only sample style](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/read-only-samples.png)

## Combos ("Works with")

A style can list related names in its description (`Combos: ...`). Its card then shows clickable "Works with" chips that select those styles or jump to a category.

## Conflicts

When one selected style's negative prompt removes another one's tags, a warning shows the count. Click it for the list of pairs; each pair offers **Remove** for either style or **Keep both**.

## Favorites

Favorites are stored on the server in `user/style_grid/favorites.json`. Favorites kept in the browser by older versions are moved there once, on the first open.

## Thumbnails

Style Grid does not generate previews. Upload one from the card menu (**Upload preview...**); the **Gallery** view shows them.

Preview files are keyed by style name plus source CSV, so the same name in two packs keeps independent previews. Older name-only preview files migrate when the name maps to one pack, or when every pack sharing the name has byte-identical `prompt` and `negative_prompt`. If the same name has diverging content across packs, upload each preview again.

## Keyboard

- `/` focuses search.
- Escape closes dialogs and menus, clears search, or closes the panel.
- Arrow keys move in the grid after you press Tab or click a tile (nothing is focused when the panel opens).
- Enter or Space toggles the focused style.
- Shift+F10 opens the context menu of a focused style card or sidebar category.

## Library loading

The panel and the node chips share one copy of the style library. Changes made in the panel (edit, create, duplicate, move, delete, import, restore) reload it at once. Each time the panel opens it asks the server whether the library changed; a CSV edited outside the panel shows on the next open, and an unchanged library is not downloaded again.

![Fullscreen mode](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/fullscreen-mode.png)
