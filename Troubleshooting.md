# Troubleshooting

**Every style shows up twice.**
The same CSV is probably in both `user/style_grid/` and `user/style_grid/imports/`. Each copy loads as a separate source. Keep only one.

**My CSVs in the extension's `data/` folder do not load.**
That folder is legacy. Move your CSVs to `ComfyUI/user/style_grid/`. Style Grid logs a startup warning when `data/` holds CSVs missing from or different to `user/style_grid/`. See [[Style Packs and Data Files]].

**I cannot edit, move or delete a style.**
It comes from the read-only `samples/` pack. Duplicate it to get an editable copy in `user/style_grid/`.

**A CSV I edited on disk does not show the change.**
The panel checks the library each time it opens. Close and reopen the panel.

**Saving presets fails with HTTP 409.**
`presets.json` is corrupt or unreadable, and Style Grid will not overwrite it. Restore it from one of the sibling `.bak` files (`.bak`, `.bak.2`, `.bak.3`).

**A wildcard token disappears with a warning.**
The category is unknown or empty, the slice matches no styles, or nesting went deeper than 3 passes. See [[Wildcards]].

**Every image in a batch got the same shuffle pick.**
That is expected: the node resolves its text once per queue run. Raise **Batch count** instead of batch size to step through the deck.

**`BREAK` in my styles does nothing.**
Style Grid does not insert or manage `BREAK`. ComfyUI's built-in CLIP Text Encode treats `BREAK` as a literal word. Use a BREAK-aware encoder such as CLIPTextEncodeBREAK from [ComfyUI-ppm](https://github.com/pamparamm/ComfyUI-ppm).

**My preview disappeared after updating.**
Previews are keyed by style name plus source CSV. Old name-only previews migrate only when the name maps to one pack or all packs sharing it have byte-identical prompts. Otherwise upload the preview again.

**"Clear prompts and selection" removed my own text.**
Since 0.0.17 it empties both text fields completely, including text you typed. Use the ✕ on individual chips to remove only specific styles.

## Security

Mutating `/style_grid/*` HTTP routes have no authentication. If you run ComfyUI with `--listen` or otherwise expose it beyond localhost, these routes are reachable from the network, the same as ComfyUI itself. Do not expose ComfyUI to untrusted networks. To report a vulnerability, follow [SECURITY.md](https://github.com/KazeKaze93/sd-comfyui-style-organizer/blob/master/SECURITY.md) (private reporting, not public issues).

## Reporting a bug

Open an issue at [GitHub Issues](https://github.com/KazeKaze93/sd-comfyui-style-organizer/issues).
