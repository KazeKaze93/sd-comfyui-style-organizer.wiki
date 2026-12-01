# Wildcards

Wildcard tokens in the node's text are expanded when the Style Grid node runs. There are two kinds:

- **Random** `{sg:category}` picks a random style from a category, driven by the node's **seed**. The same style may come up again on the next run.
- **Shuffle** `{sgd:category}` draws without repeats: every style in the category is used once before any comes back.

Both accept a slice spec: `{sg:category:spec}` and `{sgd:category:spec}`.

## Inserting a wildcard

Right-click a category in the sidebar (or focus it and press Shift+F10). While a category row is hovered or focused, the bottom of the sidebar reads *CATEGORY: right-click for options*.

![Wildcard category menu](https://raw.githubusercontent.com/KazeKaze93/sd-comfyui-style-organizer/master/docs/screenshots/wildcards.png)

| Item | What it does |
|---|---|
| **Random** | Inserts `{sg:<category>}` (whole category, may repeat) |
| **Shuffle** | Inserts `{sgd:<category>}` (whole category, no repeats between queue runs) |
| **Pick styles...** | Opens the slice bar: a **Random / Shuffle** toggle, the picked count, **Select all**, **Clear**, **Cancel** and **Add wildcard**. Tick styles (search and source filter still apply; **Select all** covers the visible list), then **Add wildcard** inserts a compact `{sg:<category>:<spec>}` or `{sgd:<category>:<spec>}`. It stays disabled while nothing is picked. |

You can also type or paste tokens by hand.

## Syntax

- **Whole category:** `{sg:body}`. The category match is case-insensitive.
- **Slice:** `{sg:body:Tanned,Shortstack}`, a comma-separated list of name suffixes without the category prefix (not `BODY_Tanned`).
- **Exclude:** a leading `-`, as in `{sg:body:-Tanned}`.
- **Prefix glob:** a trailing `*`, as in `{sg:body:Male_*}`.
- **Resolution:** includes are unioned, then excludes are subtracted. A slice that matches nothing resolves to empty and the node shows a warning. The UI writes the shortest correct form; the resolver understands all forms.

The `{sgd:...}` spec grammar is identical, and the order of entries does not matter.

## How expansion works

- In the positive field (`text`) a wildcard pulls the style's `prompt`; in the negative field (`negative_text`) it pulls `negative_prompt`.
- A wildcard in the positive field also adds the picked style's `negative_prompt` to the negative output, after your negative text, in token order; duplicates are then merged. The same token in the negative field reuses the positive pick (the k-th occurrence pairs with the k-th one). A negative tag that also appears in the expanded positive is dropped and logged.
- Nested tokens resolve in up to 3 passes. Leftovers after that are stripped with a warning.
- An empty chosen field resolves to an empty string, on both sides.
- The source filter limits the pool: a specific CSV uses only that pack, All Sources uses the merged library.
- An unknown or empty category leaves the raw token in place through the nested passes, then strips it with a warning.

## Random wildcards and the seed

`{sg:...}` picks come from the node's **seed** input. The same seed and text give the same picks: set the seed to `fixed` to repeat a result, or keep `randomize` for new picks on every queue run. Workflows saved before the seed input existed load with `randomize`.

## Shuffle wildcards

- **One queue run, one draw.** The node resolves its text once per run, so every image in one latent batch shares the same draw. To step through the deck, queue several runs (**Batch count**), not a larger batch size.
- **Deck strip.** While a shuffle chip is active, the panel shows `seed N, next draw #M` next to the chips. **Restart** goes back to the first draw; **New deck** picks a new random seed and starts over. The position advances by itself after every queue run.
- **Range.** A deck has up to 9,999 positions per seed. When you run out, press **New deck**.
- **Several tokens.** Repeating the same token in one prompt draws a different style for each occurrence.
- **Positive and negative.** The same shuffle token in both fields resolves to the same style.
- **Duplicates across packs.** Styles with identical prompt and negative prompt count once.
- **Independent of `{sg:...}`.** Random wildcards follow the node's seed, not the deck seed or position. Mixing both kinds in one prompt is fine.
- **Saved state.** The deck seed and position are stored in two optional inputs that stay hidden on the node and are saved with the workflow. Workflows saved before load as before.

## Chips

Each active wildcard appears as a chip in the panel's selected bar and on the node. A slice chip shows the resolved pool size (how many styles the token can pick from), with those style names in the tooltip. A wildcard chip for a single style shows that style's name in the panel tray, for example `accessory: Bangles Stacked`. Shuffle chips have their own icon; both kinds are saved in presets and restored as the same kind.
