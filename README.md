<div align="center">

<img src="assets/loading_purpura.svg" alt="PurpuleIDE loading screen" width="240">

# PurpuleIDE

**A tiny block-based IDE built with PenguinMod. Runs in any browser, no install.**

[English](README.md) · [Español](README.es.md)

</div>

---

## About

PurpuleIDE is a mini block editor: pick blocks from the palette, stack them under the `when start` hat, and the program is stored as a list of text blocks. You can export your program as text and import it again later.

## Features

- Block palette organized by category: **control**, **looks**, **movement**, **pen**
- Movement blocks: `move () steps`, `rotate ↻ / ↺ ()`, `jump`, `go to x: y:`, `set x to`, `set y to`
- Pen blocks: `pen up`, `pen down`, `stamp`, `clear`
- `move () steps` and `rotate ↻ / ↺` are editable (you can change the numbers)
- Fast project loading
- `delete last block` button to undo the last block
- **Export / Import** your programs as text (import validates every block and tells you which one is not official)
- Single-file build: just open `index.html`

## Run it

**Online (GitHub Pages)**

1. Go to **Settings → Pages**
2. Source: *Deploy from a branch* → `main` / `(root)`
3. Open `https://X-Center-Officia.github.io/PurpuleIDE/`

**Locally**

```bash
git clone https://github.com/X-Center-Officia/PurpuleIDE.git
cd PurpuleIDE
# just open index.html in your browser, or:
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Import / Export

1. Press **export** to get your program as text (blocks separated by `|`).
2. Press **import**, paste the text in the prompt and confirm.
3. Leave the prompt empty to cancel.

If the text contains a block that does not exist in PurpuleIDE, the import is cancelled and the unofficial block is shown.

## Project structure

```
PurpuleIDE/
├── index.html            # the whole app (PenguinMod Packager build)
├── assets/
│   ├── import_purpura.svg    # purple "import" button
│   └── loading_purpura.svg   # purple loading screen
├── README.md
├── README.es.md
├── LICENSE
└── .nojekyll
```

## Changelog

**V1.0**
- First release

**V1.1**
- Added blocks `go to x, y`, `set x to` and `set y to`
- Fixed bug where import did not accept `rotate 15 right`

**V1.2**
- Fixed bug where cancelling the import deleted all your code
- Added the **pen** category with blocks `pen up`, `pen down`, `stamp` and `clear`

**V1.3**
- Projects load faster
- `move 10 steps`, `rotate left` and `rotate right` are now editable!

## Credits

Made by [X-Center-Officia](https://github.com/X-Center-Officia) (smallpig582 on PenguinMod). Built with [PenguinMod](https://penguinmod.com/) and the PenguinMod Packager (based on [Scratch](https://scratch.mit.edu/)).

## License

MIT for the PurpuleIDE project itself, see [LICENSE](LICENSE). Third-party code bundled inside `index.html` keeps its own licenses.
