# Style Grid for ComfyUI

Style Grid is a ComfyUI custom node that replaces a flat style dropdown with a searchable, categorized card grid. You browse your CSV style packs in a panel, apply styles to the node's positive and negative text, and the node outputs two STRING values for your text encode nodes. It is the ComfyUI port of the [WebUI extension](https://github.com/KazeKaze93/sd-webui-style-organizer), with search, favorites, presets and wildcards.

**Who it is for:** ComfyUI users who keep prompt styles in CSV packs and want to pick, combine and randomize them visually instead of copying text by hand.

**Supported host:** ComfyUI and its frontend. For A1111, Forge and reForge, use the separate WebUI extension.

![Style Grid overview](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/grid-overview.png)

## Pages

- [[Installation]]: install through ComfyUI-Manager or git, and how to update
- [[Getting Started]]: add the node, wire its outputs, open the panel, chips on the node
- [[Working with Styles]]: header, search, views, editing, conflicts, favorites, thumbnails, keyboard
- [[Wildcards]]: random `{sg:...}` and shuffle `{sgd:...}` tokens
- [[Presets and Backup]]: presets, JSON import/export, backup and restore
- [[Style Packs and Data Files]]: where packs and runtime data live, migration, cleanup
- [[Troubleshooting]]: duplicates, BREAK, missing CSVs, security
- [[Development]]: links to the developer documentation in the repository

## Links

- [Releases](https://github.com/KazeKaze93/sd-comfyui-style-organizer/releases)
- [Discussions](https://github.com/KazeKaze93/sd-comfyui-style-organizer/discussions)
- [Changelog](https://github.com/KazeKaze93/sd-comfyui-style-organizer/blob/master/CHANGELOG.md)
- [Issues](https://github.com/KazeKaze93/sd-comfyui-style-organizer/issues)
