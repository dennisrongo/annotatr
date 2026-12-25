<p align="center">
  <a href="https://dennisrongo.github.io/annotatr/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/readme/hero-dark.webp">
      <img src="docs/readme/hero-light.webp" alt="Annotatr: arrows, boxes and notes drawn over a presentation on a live screen" width="100%">
    </picture>
  </a>
</p>

<h1 align="center">Annotatr</h1>

<p align="center">
  <b>Draw on your screen while you record, present or explain.</b><br>
  Press a hotkey, point something out, and watch it fade away on its own.
</p>

<p align="center">
  <a href="https://github.com/dennisrongo/annotatr/releases/latest"><img alt="Download Annotatr" src="https://img.shields.io/badge/Download_for_macOS_and_Windows-0A84FF?style=for-the-badge"></a>
  <a href="https://dennisrongo.github.io/annotatr/"><img alt="Try the live demo" src="https://img.shields.io/badge/Try_the_live_demo-FF453A?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://github.com/dennisrongo/annotatr/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dennisrongo/annotatr?label=release&color=2ea043"></a>
  <img alt="macOS, Windows and Linux" src="https://img.shields.io/badge/macOS_%C2%B7_Windows_%C2%B7_Linux-555555">
  <img alt="Built with Tauri 2 and Rust" src="https://img.shields.io/badge/Tauri_2-Rust-24C8DB?logo=tauri&logoColor=white">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-2ea043"></a>
</p>

<p align="center">
  <a href="https://dennisrongo.github.io/annotatr/">Website</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#shortcuts">Shortcuts</a> ·
  <a href="docs/DEVELOPMENT.md">Development</a> ·
  <a href="https://github.com/dennisrongo/annotatr/releases">Releases</a>
</p>

<br>

<p align="center">
  <img src="docs/readme/demo.webp" alt="Drawing arrows, boxes and text over an app with Annotatr" width="820">
</p>

## Why

Showing beats telling, but most drawing tools make you stop, switch windows and clean up afterwards. Annotatr draws straight over whatever is on screen. It works with any recorder or call (OBS, Loom, Zoom), because the marks are simply on your screen.

## What you get

- **Eight drawing tools.** Arrow, line, box, circle, diamond, freehand, highlighter and text.
- **Marks that clean up after themselves.** Shapes fade out after the time you set, or stay until you clear them.
- **Two looks.** Clean strokes, or a hand-drawn style.
- **A toolbar that keeps out of the way.** It doesn't take focus from the app you are showing. Drag it anywhere, make it small, or turn its opacity down.
- **Second thoughts welcome.** Undo, or switch to edit mode to move, restyle or delete a shape you already drew.
- **Every screen.** The overlay follows your cursor from monitor to monitor and stays sharp on high-density displays.

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/readme/classic.webp" alt="Classic style: clean arrows, boxes and circles on a slide"></td>
    <td align="center" width="50%"><img src="docs/readme/sketchy.webp" alt="Sketchy style: the same shapes with a hand-drawn line"></td>
  </tr>
  <tr>
    <td align="center"><b>Classic</b><br><sub>Clean strokes</sub></td>
    <td align="center"><b>Sketchy</b><br><sub>Hand-drawn, with <a href="https://roughjs.com/">rough.js</a></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/readme/chart.webp" alt="A box, an arrow and a circle pointing out numbers on a dashboard"></td>
    <td align="center" width="50%"><img src="docs/readme/settings.webp" alt="The settings window"></td>
  </tr>
  <tr>
    <td align="center"><b>Over any app</b><br><sub>Dashboards, slides, code, video calls</sub></td>
    <td align="center"><b>Yours to set up</b><br><sub>Colors for each tool, sizes, fade time, shortcuts, light or dark</sub></td>
  </tr>
</table>

## Get started

1. Get the installer from the [latest release](https://github.com/dennisrongo/annotatr/releases/latest): the `.dmg` for macOS (Intel and Apple silicon) or the `setup.exe` for Windows. On Linux, [build it from source](docs/DEVELOPMENT.md).
2. Press <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>D</kbd> to bring up the toolbar.
3. Pick a tool and draw. For text, click, type, and press <kbd>Enter</kbd>.
4. Press <kbd>Esc</kbd> when you are done.

<p align="center">
  <img src="docs/readme/toolbar.webp" alt="The Annotatr toolbar with its drawing tools, color, undo and clear" width="640">
</p>

New versions show up in the Settings window, ready to install with one click.

## Shortcuts

These work from any app, and you can change every one of them in Settings. Annotatr warns you when a combination is already taken.

| Tool | Shortcut | | Tool | Shortcut |
| --- | --- | --- | --- | --- |
| Show or hide the toolbar | `Ctrl+Shift+D` | | Diamond | `Ctrl+Shift+G` |
| Arrow | `Ctrl+Shift+A` | | Freehand | `Ctrl+Shift+F` |
| Line | `Ctrl+Shift+L` | | Highlighter | `Ctrl+Shift+H` |
| Circle | `Ctrl+Shift+C` | | Text | `Ctrl+Shift+T` |
| Box | `Ctrl+Shift+B` | | | |

While you are drawing (use `Cmd` in place of `Ctrl` on a Mac if you like):

| Action | Shortcut |
| --- | --- |
| Undo the last shape | `Ctrl+Z` |
| Clear everything | `Ctrl+Shift+X` |
| Turn edit mode on or off | `Ctrl+E` |
| Cancel the shape, or close the overlay | `Esc` |

## Build it yourself

```bash
git clone https://github.com/dennisrongo/annotatr.git
cd annotatr
npm install
npm run tauri:dev
```

You need Node.js 18 or newer and Rust. [Development](docs/DEVELOPMENT.md) has the tools for each system, the project layout and local builds. [Releasing](docs/RELEASE.md) covers signing, notarization and auto-updates.

Ideas, bugs and pull requests are welcome: [open an issue](https://github.com/dennisrongo/annotatr/issues).

## License

[MIT](LICENSE)

---

<p align="center">
  Made by <a href="https://dennisrongo.com">Dennis Rongo</a> · <a href="https://www.youtube.com/@codingmenace">YouTube</a>
</p>
