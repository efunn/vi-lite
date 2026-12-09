# Vi-Lite for Mardo (`mardo.vi-lite`) — Preview

> **Experimental preview.** Published for early feedback and not listed in the official `mardo.app/plugins/` catalog yet.

Lightweight Vi modal editing for Mardo inspired by Sublime Text’s Vintage mode: small, bounded, predictable, and native — **0 WebKit**. It is **Vi-Lite**, not a full Vim clone.

- **Insert mode stays 100% native AppKit:** IME, dead keys, keyboard layouts, and macOS text behavior pass straight through.
- **`⌘` shortcuts stay Mac-native:** `⌘S` saves explicitly, `⌘C`/`⌘V` use the macOS clipboard, `⌘Z`/`⇧⌘Z` undo/redo, and `⌘W`/`⌘Q`/`⌘,` are never intercepted.
- **Instant escape hatches:** Press **`⌘.`** anytime to pause/reclaim taken keys, run **`Toggle Vi-Lite Mode`** from the Command Palette (`⇧⌘K`), or enable **Start in Insert mode** in **Settings (`⌘,`) → Plugins → Vi-Lite**.

![Vi-Lite modal editing in Mardo showing the translucent native Normal-mode block caret and bottom-left NORMAL indicator with zero WebKit](screenshots/preview.png)

---

## Install (Preview — requires Mardo 1.2.0+; translucent block caret on 1.2.2+)

**In Mardo (easiest, no Terminal needed):**

1. Download [`mardo.vi-lite-0.9.1.zip`](https://github.com/mardo-plugins/vi-lite/releases/download/v0.9.1/mardo.vi-lite-0.9.1.zip) (or from [Releases](https://github.com/mardo-plugins/vi-lite/releases)).
2. Open **Mardo → Settings (`⌘,`) → Plugins → Install…** and select the downloaded `.zip` (or the unzipped `mardo.vi-lite.mardoplugin` folder if Safari unpacked it).

**Or via Terminal** (requires **Mardo → Use Mardo from Terminal…** installed; check `mardo --version` prints `1.2.0` or newer):

```sh
mardo plugin install https://github.com/mardo-plugins/vi-lite/releases/download/v0.9.1/mardo.vi-lite-0.9.1.zip
```

---

## What’s supported

- **Modes & native cursor:** Normal (translucent single-character block on Mardo 1.2.2+; crisp underline on Mardo 1.2.0–1.2.1), Insert (bar), Visual (`v`, underline), Visual Line (`V`, underline), plus bottom-left mono mode indicator.
- **Cancel everywhere:** `Escape`, `Ctrl-[`, and `Ctrl-C` all exit Insert, exit Visual, cancel pending operators/counts, and dismiss `/` `?` `:` prompts.
- **Motions:**
  - `h j k l`, arrows, `space`, `backspace`, `enter`, `+`, `-` (with sticky vertical column across blank/short lines)
  - `w b e W B E ge gE`
  - `0 ^ $ g_` (`home` / `end`)
  - `gg`, `G`, `<n>G`, `<n>gg`, `:<line>` (O(log N), no full-file scans)
  - `f t F T ; ,`
  - `%` (matching `()`, `[]`, `{}`), `{ }`, `H M L`
  - `Ctrl-D` / `Ctrl-U` (half page), `Ctrl-F` / `Ctrl-B` (full page), `zz` / `zt` / `zb` (center / top / bottom)
  - `/`, `?`, `n`, `N` (smartcase regex search), `*`, `#` (word under cursor)
- **Operators & editing:**
  - `d c y > <` with motions, text objects, counts, and doubled line forms (`dd cc yy >> <<`)
  - `i a I A o O` (preserves indentation on `o`/`O`; supports counted inserts like `3i-<Esc>` and `3o-<Esc>`)
  - `x X D C Y s S r ~ J p P u Ctrl-R`
  - **Dot repeat (`.`):** repeats operators, changes with Insert text (across Backspace/IME/paste), counted inserts, `>>`/`<<`, and Visual edits; `<count>.` overrides the count (`dw` → `3.`, `2dd` → `3.`).
- **Text objects:** `iw aw iW aW`, quotes (`"` `'` `` ` `` — seeks forward on the line), pairs (`() [] {} <> b B` — seeks forward on the line), paragraphs (`ip ap`).
- **Visual mode (`v` / `V` / `gv`):** motions, text objects, `o` (swap anchor), `d x c s y p P > < ~ u U J`. Drag-selecting with the mouse enters Visual mode on that selection; clicking returns cleanly to Normal mode.
- **Session registers (`"`):** unnamed `""`, yank `"0`, black-hole `"_`, named `"a`–`"z` (and append `"A`–`"Z`), shared across editors in the same Mardo session.
- **View (read-only) mode:** Navigation, search, and yanking work normally; mutating commands refuse cleanly with a reminder to press `⌘E`.

---

## Intentionally not supported

- **No macros (`q` / `@`)**
- **No system clipboard sync (`"+` / `"*`)** — session registers stay separate from `⌘C` / `⌘V` (zero clipboard permission).
- **No Ex command language** (`:s`, splits, buffers, `:w`, `:q`) — Mardo owns windows/files and explicit `⌘S` save (`:<line>` works; `:w`/`:q` show a reminder).
- **No marks (`m` / `'`), Visual Block (`Ctrl-V`), or `.vimrc` remapping engine.**
- **Source-line motion only:** Motions operate on logical source lines rather than soft-wrapped visual lines (`gj`/`gk`). In Rendered Edit mode, Mardo reveals Markdown syntax under the cursor as you move across it.

---

## Feedback

Please open an issue on this repository with any “why did it do that?” muscle-memory bug or edge case you hit while editing real Markdown.

## License

MIT — Copyright © Floof Logic.
