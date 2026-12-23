# navo themes for BiliMusic

Six colour themes for [BiliMusic](https://github.com/licpp/BiliMusic-Desktop), packaged as theme plugins for the BiliMusic plugin platform (app 0.5.0+), plus the Komi Manga preview plugins.

| Plugin ID | Theme | Light | Dark | Accent (light / dark) |
| --- | --- | --- | --- | --- |
| navo.lucent | Lucent 湖水青 | warm grey #FAF9F7 | #1C1C1E | #0F7A87 / #4DD0E1 |
| navo.nocturne | Nocturne 午夜蓝 | #FAFAFA | #000000 | #006BD6 / #409CFF |
| navo.verdant | Verdant 苔原绿 | #F6F4EE | #10160F | #467153 / #6FBF8C |
| navo.nord | Nord 极地蓝 | #ECEFF4 | #2E3440 | #4B6A91 / #88C0D0 |
| navo.gruvbox | Gruvbox 复古暖 | #F9F5D7 | #282828 | #AA3803 / #FE8019 |
| navo.solarized | Solarized 日光 | #FDF6E3 | #002B36 | #1D6CA2 / #2CA9A0 |

All six are pure theme plugins: `entry: null`, no permissions, no executable code — only `contributes.themes` pointing at a JSON palette. Each ships a light and a dark palette (13 tokens).

### Komi Manga preview

The Komi Manga series is available as three preview plugins. Their styles, icons and player layout are still being refined and may change in later releases; feedback is welcome.

| Plugin ID | Plugin | Contents | Requires |
| --- | --- | --- | --- |
| navo.komi-manga | Komi Manga 纸墨 | Themes `纸墨` and `霓虹墨`, each with light and dark palettes, grid background and Anton headings | BiliMusic 0.6.4+ |
| navo.komi-manga-icons | Komi Manga 图标 | `墨线` icon theme covering 152 icon slots, with filled active states | BiliMusic 0.6.2+ |
| navo.komi-manga-player | Komi Manga 播放页 | Player layout `Komi Manga · 播放页` and preset `Komi Manga · 纸墨舞台` | BiliMusic 0.6.3+ |

These are declaration-only plugins too: `entry: null`, no permissions, no executable code. Source files live under `plugins/navo-komi-manga*`, and the packaged release assets are built from those directories with BiliMusic's plugin-tools CLI.

## Install

1. Open **我的 → 设置 → 功能 → 插件**.
2. Find the theme in the plugin market and install it.
3. Open the plugin detail page and pick the palette under **外观**.
4. Switch the app between light and dark in **设置 → 外观 → 主题**; the palette follows automatically.

For the Komi Manga preview plugins, install the theme, icon and player packages from the plugin market, then pick them under **外观**: 插件主题 (纸墨 / 霓虹墨), 图标风格 (墨线) and 播放搭配 (Komi Manga · 纸墨舞台).

## Build

```bash
node ../prepare-repo.mjs   # regenerates plugin sources and dist/*.bmplugin from ../navo-*/
```

`dist/release-manifest.json` lists the packaged files with their sha256; release assets must match these bytes exactly.

Komi Manga preview plugins are built from `plugins/navo-komi-manga*` with `node packages/plugin-tools/dist/cli.mjs build <plugin-dir>` from a BiliMusic checkout.

## Palette notes

The BiliMusic theme contract exposes twelve colour tokens (`background`, `surface`, `surfaceRaised`, `textPrimary`, `textMuted`, `border`, `accent`, `accentForeground`, `selection`, `focus`, `danger`, `warning`, `success`). Every accent, muted, danger, warning and success value in these palettes is nudged in HSL space until it reaches at least 4.5:1 contrast against all three surfaces, because the host falls back to pure black/white when a token fails that check.

## License and attribution

The plugin packaging and the Lucent palette are MIT (see `LICENSE`). The other five palettes are adapted from the theme set in [NaivG/bilimusic](https://github.com/NaivG/bilimusic) (AGPL-3.0) — colour values only, no code copied. Nord, Gruvbox and Solarized are originally by Arctic Ice Studio, Pavel Pertsev and Ethan Schoonover respectively. Full details are in `NOTICE.md` and in each `plugins/*/themes/NOTICE.txt`, which is shipped inside every package.

The Komi Manga preview plugins are original work for this repository. The theme package bundles the Anton font under the SIL Open Font License 1.1 (`assets/OFL.txt` in the package and `plugins/navo-komi-manga/assets/OFL.txt` here). The icon package combines original hand-drawn icons with Lucide icons; the Lucide license and attribution ship inside the package as `icons/LICENSE.txt`. The paper texture, themes, layout and preset are original.
