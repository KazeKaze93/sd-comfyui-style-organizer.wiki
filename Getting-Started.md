# Getting Started

## Add and wire the node

1. Add the **Style Grid** node to your workflow (category *Style Grid* in the node search).
2. Connect its two STRING outputs, **positive** and **negative**, to the `text` inputs of your text encode nodes. In current ComfyUI you drag a STRING output onto the text widget (or its socket) to turn that widget into an input; no separate "Convert text to input" step is needed.

![Node wiring: Style Grid connected to CLIP Text Encode](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/node-wiring.png)

The node has two text fields, `text` (positive) and `negative_text`, and a **seed** input that drives random wildcards (see [[Wildcards]]). The negative output also carries the negative prompts of styles picked by wildcards in the positive text.

## Open the panel and apply styles

1. Click **Browse Styles** on the node.
2. Search or browse by category in the sidebar.
3. Click a style card to apply it to the node's text fields. Select several to combine them.

The panel follows the ComfyUI light or dark palette automatically and can go fullscreen for large packs. Details: [[Working with Styles]].

## Chips on the node

Between the seed and **Browse Styles**, the node shows what is applied to it: one chip per style whose text is still in the prompt, and one purple chip per wildcard token (a die icon for `{sg:...}`, a deck icon for `{sgd:...}`). Nothing is shown when nothing is applied. The node grows and shrinks with the chip row; a height you set by resizing the node is kept.

![Chips on the node](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/node-chips.png)

- **✕** on a style chip removes that style from the node, the same way as in the panel. **✕** on a wildcard chip removes the token. Both register an undo step.
- Clicking a chip, or **+N** when there are more chips than two rows hold, opens the panel for this node.
- Delete or Backspace removes a chip only when it was reached with the keyboard, so canvas shortcuts keep working after a mouse click.
- Reordering styles in the panel's tray reorders the node text and the chips.
- Typing or pasting a style's whole text (positive and negative) into the node also shows it as applied, on the node and in the panel.
- Chips are rebuilt from the workflow (load, undo, paste) and are not saved into it. Nodes from older workflows get their chips from the style library.

## How applied text is handled

Applying a style keeps the first occurrence of a tag (and its weight), so removing the style restores the prompt exactly. At generation the node removes weighted duplicates and keeps the highest weight, unless one occurrence is a de-emphasis (below 1.0), in which case the first occurrence wins.
