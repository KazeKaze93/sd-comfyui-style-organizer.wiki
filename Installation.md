# Installation

## ComfyUI-Manager (recommended)

1. Open ComfyUI-Manager and go to **Custom Nodes Manager**.
2. Search for "Style Grid" and click **Install**.
3. Restart ComfyUI when prompted.

## Manual install with git

1. Open a terminal in `ComfyUI/custom_nodes`.
2. Clone the repository:

   ```
   git clone https://github.com/KazeKaze93/sd-comfyui-style-organizer
   ```

3. Restart ComfyUI. The **Style Grid** node is then available in the node search.

## Updating

- Installed through ComfyUI-Manager: use Manager's own **Update** / **Check for updates** flow.
- Installed with git: run `git pull` inside the extension folder, then restart ComfyUI.

Your packs, presets, favorites, thumbnails and backups live under ComfyUI's user directory (`user/style_grid/`), not inside the extension folder, so uninstalling or reinstalling the node does not remove them. See [[Style Packs and Data Files]].

## First run

The extension ships one small read-only sample pack (`samples/demo.csv`) so the grid is not empty. To add your own packs, drop CSV files into `ComfyUI/user/style_grid/`. Next: [[Getting Started]].
