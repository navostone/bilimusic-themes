# navo themes for BiliMusic

Six colour themes for [BiliMusic](https://github.com/licpp/BiliMusic-Desktop), packaged as theme plugins for the BiliMusic plugin platform (app 0.5.0+).

| Plugin ID | Theme | Light | Dark | Accent (light / dark) |
| --- | --- | --- | --- | --- |
| navo.lucent | Lucent 湖水青 | warm grey #FAF9F7 | #1C1C1E | #0F7A87 / #4DD0E1 |
| navo.nocturne | Nocturne 午夜蓝 | #FAFAFA | #000000 | #006BD6 / #409CFF |
| navo.verdant | Verdant 苔原绿 | #F6F4EE | #10160F | #467153 / #6FBF8C |
| navo.nord | Nord 极地蓝 | #ECEFF4 | #2E3440 | #4B6A91 / #88C0D0 |
| navo.gruvbox | Gruvbox 复古暖 | #F9F5D7 | #282828 | #AA3803 / #FE8019 |
| navo.solarized | Solarized 日光 | #FDF6E3 | #002B36 | #1D6CA2 / #2CA9A0 |

All six are pure theme plugins: `entry: null`, no permissions, no executable code — only `contributes.themes` pointing at a JSON palette. Each ships a light and a dark palette (13 tokens).

## Install

1. Open **我的 → 设置 → 功能 → 插件**.
2. Find the theme in the plugin market and install it.
3. Open the plugin detail page and pick the palette under **外观**.
4. Switch the app between light and dark in **设置 → 外观 → 主题**; the palette follows automatically.

## Build

```bash
node ../prepare-repo.mjs   # regenerates plugin sources and dist/*.bmplugin from ../navo-*/
```

`dist/release-manifest.json` lists the packaged files with their sha256; release assets must match these bytes exactly.

## Palette notes

The BiliMusic theme contract exposes twelve colour tokens (`background`, `surface`, `surfaceRaised`, `textPrimary`, `textMuted`, `border`, `accent`, `accentForeground`, `selection`, `focus`, `danger`, `warning`, `success`). Every accent, muted, danger, warning and success value in these palettes is nudged in HSL space until it reaches at least 4.5:1 contrast against all three surfaces, because the host falls back to pure black/white when a token fails that check.

## License and attribution

The plugin packaging and the Lucent palette are MIT (see `LICENSE`). The other five palettes are adapted from the theme set in [NaivG/bilimusic](https://github.com/NaivG/bilimusic) (AGPL-3.0) — colour values only, no code copied. Nord, Gruvbox and Solarized are originally by Arctic Ice Studio, Pavel Pertsev and Ethan Schoonover respectively. Full details are in `NOTICE.md` and in each `plugins/*/themes/NOTICE.txt`, which is shipped inside every package.
