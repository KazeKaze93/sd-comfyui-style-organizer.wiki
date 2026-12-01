# Development

Developer documentation lives in the repository. This page only points to it.

- [README: Development](https://github.com/KazeKaze93/sd-comfyui-style-organizer/blob/master/README.md#development): enabling the repo's Git hooks, what the `pre-push` hook checks, and the Python and UI test, typecheck, lint and build commands.
- [CHANGELOG.md](https://github.com/KazeKaze93/sd-comfyui-style-organizer/blob/master/CHANGELOG.md): changes per release.
- [SECURITY.md](https://github.com/KazeKaze93/sd-comfyui-style-organizer/blob/master/SECURITY.md): supported versions and how to report a vulnerability.
- [docs/screenshots/README.md](https://github.com/KazeKaze93/sd-comfyui-style-organizer/blob/master/docs/screenshots/README.md): how the README screenshots are produced.

In short: quality checks run locally through a Git `pre-push` hook; there is no GitHub Actions CI. The panel UI source is in `ui/`, and its built bundle is committed under `web/ui/`.

The WebUI version (A1111, Forge, reForge) is a separate codebase: [sd-webui-style-organizer](https://github.com/KazeKaze93/sd-webui-style-organizer).
