<p align="center">
  <img src="06_README-Hero/PNG/digrab-readme-hero.png" alt="Digrab" width="100%">
</p>

# Digrab brand kit

Everything needed to use the Digrab identity: the symbol, the wordmark, lockups, icons, avatars, social templates, the brand guidelines and the fonts. Digrab is a userscript that turns file-host part pages into direct download links; its code lives in [paodelonga/digrab](https://github.com/paodelonga/digrab).

Version 1.0 · December 2026

<table>
  <tr>
    <td align="center"><img src="02_Logo/Previews/Lockups/digrab-lockup-horizontal-primary-on-light-preview.png" alt="Horizontal lockup on light" width="100%"></td>
    <td align="center"><img src="02_Logo/Previews/Lockups/digrab-lockup-horizontal-primary-on-dark-preview.png" alt="Horizontal lockup on dark" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><img src="02_Logo/Previews/Lockups/digrab-lockup-stacked-primary-on-light-preview.png" alt="Stacked lockup" width="60%"></td>
    <td align="center"><img src="02_Logo/Previews/Lockups/digrab-lockup-horizontal-swapped-on-blue-preview.png" alt="Swapped lockup on blue" width="100%"></td>
  </tr>
</table>

## Start here

1. Read `01_Brand-Guidelines/Digrab-Brand-Guidelines-v1.0.pdf`. It covers the symbol and how it is built, clear space, the wordmark, lockups, color, colorways, the circle tile and avatars, the layout of every template, and the file map.
2. Find your use in the table below and take the file it names.
3. For colors and type settings only, `01_Brand-Guidelines/Digrab-Color-and-Type-Spec-v1.0.pdf` is three pages.

To put the icon in the userscript header, convert the two files in `03_Icons/Userscript` to data URIs:

```sh
printf '// @icon     data:image/png;base64,%s\n'   "$(base64 -w0 03_Icons/Userscript/digrab-userscript-icon-16px.png)"
printf '// @icon64   data:image/png;base64,%s\n'   "$(base64 -w0 03_Icons/Userscript/digrab-userscript-icon-64px.png)"
```

## The mark

Three strands of different heights meet in one arrowhead, white on a blue squircle. Each strand stands for one part of a multi-part download. The middle strand sits on the tile's vertical axis and the glyph is centered in the tile. The wordmark is Mona Sans (weight 700, width 110, optical size 72), outlined and spaced by hand, with a rounded-square dot on the i that echoes the tile.

<table>
  <tr>
    <td align="center"><img src="02_Logo/Previews/Symbols/digrab-symbol-squircle-primary-preview.png" alt="Symbol, squircle tile" width="100%"><br><sub>Squircle tile</sub></td>
    <td align="center"><img src="02_Logo/Previews/Symbols/digrab-symbol-circle-primary-preview.png" alt="Symbol, circle tile" width="100%"><br><sub>Circle tile</sub></td>
    <td align="center"><img src="02_Logo/Previews/Symbols/digrab-symbol-squircle-swapped-preview.png" alt="Symbol, swapped" width="100%"><br><sub>Swapped</sub></td>
    <td align="center"><img src="02_Logo/Previews/Symbols/digrab-symbol-squircle-reversed-on-dark-preview.png" alt="Symbol, reversed on dark" width="100%"><br><sub>Reversed on dark</sub></td>
  </tr>
</table>

## Templates

The README hero, the social cards, the header and the post are layered: open the SVG or the PSD to swap the tagline or the product panel without redrawing anything.

<table>
  <tr>
    <td><img src="05_Social/PNG/digrab-social-card-stacked.png" alt="Social card, stacked" width="100%"></td>
    <td><img src="05_Social/PNG/digrab-social-card-centered.png" alt="Social card, centered" width="100%"></td>
  </tr>
</table>

## Which file for which use

| Use | File |
|---|---|
| Website, app, docs, README | `02_Logo/**/SVG`, PNG as fallback |
| Slides, documents, email | `02_Logo/**/PNG`, transparent, 512 to 2048 px |
| Commercial print | `PDF-CMYK` (K100 for black) or `EPS` (RGB and gray); proof with the printer |
| Illustrator, Affinity, Figma, Inkscape | `PDF-RGB` (live paths) or `SVG` |
| A logo on a dark or colored page | the variant named for that ground: `primary-on-dark`, `swapped-on-dark`, `reversed-on-dark`, `swapped-on-blue` |
| Small headers and footers | `02_Logo/Lockup/Small` (tile 20, 24 and 32 px, at 1x and 2x) |
| Browser tab, bookmarks | `03_Icons/Favicon`: `favicon.ico`, `favicon.svg`, PNG 16 to 512 px |
| Home screen, PWA | `03_Icons/App-icons`: Apple touch 180 px, Android 192 px, 512 px maskable, 1024 px |
| Tampermonkey, Violentmonkey | `03_Icons/Userscript`: `@icon` 16 px, `@icon64` 64 px, compact SVG |
| Profile picture | `04_Avatars` (`circle-field-primary` by default) |
| Social card, header, post, README hero | `05_Social`, `06_README-Hero`: the PNG to use, the layered SVG or PSD to edit |
| The product panel | `07_Product-UI` |
| Animated symbol | `09_Motion`: WebM with transparency, GIF, HTML |
| A logo variant on its ground | `02_Logo/Previews` |

## Contents

```
01_Brand-Guidelines/   guidelines and color and type spec (PDF)
02_Logo/
  Symbol/{Squircle,Circle}/{SVG,PDF-RGB,PDF-CMYK,EPS,PNG}
  Lockup/{Horizontal,Stacked,Horizontal-Di-accent,Horizontal-Circle}/{SVG,PDF-RGB,PDF-CMYK,EPS,PNG}
  Lockup/Small/{SVG,PNG}
  Wordmark/{SVG,PDF-RGB,PDF-CMYK,EPS,PNG}
  Previews/{Lockups,Symbols,Wordmarks}
03_Icons/{Favicon,App-icons,Userscript}
04_Avatars/{SVG,PNG}
05_Social/{SVG-layered,PSD-layered,PNG}   stacked and centered cards, header 1500 x 500, post 1080 x 1080
06_README-Hero/{SVG-layered,PSD-layered,PNG}
07_Product-UI/         the panel states, 3x captures, in English and Portuguese
08_Fonts/              Mona Sans (variable) and its license
09_Motion/             symbol animation: WebM, GIF, HTML
```

## Names

`digrab-<asset>-<layout>-<variant>[-<size>].<ext>`, lowercase, hyphens: `digrab-symbol-squircle-primary-rgb.pdf`, `digrab-lockup-horizontal-primary-on-dark-1024px.png`, `digrab-wordmark-white.svg`.

- Symbol variants: `primary`, `swapped`, `black`, `white`, `reversed-on-light`, `reversed-on-dark`, `glyph-blue`, `glyph-light-blue` (the last two only as squircle).
- Lockup variants name their ground: `primary-on-light`, `primary-on-dark`, `swapped-on-blue`, `swapped-on-dark`, `reversed-on-light`, `reversed-on-dark`, plus `black` and `white`. Di-accent lockups exist for the first four; circle lockups for `primary-on-light`, `primary-on-dark`, `black` and `white`.
- The size in a PNG name is the width in px; for symbols and avatars, the side of the square. `-rgb.pdf` and `-cmyk.pdf` name the color model.
- Wordmark cuts: `digrab-wordmark-*` (square dot), `digrab-wordmark-round-dot-*`, `digrab-wordmark-small-*` (looser spacing for small sizes). Colors: `black` (`#000000`), `ink` (`#15171C`), `white`, `blue`. PNG at 512, 1024 and 2048 px.
- `-pt-br` marks the Portuguese README hero and the Portuguese panel captures.
- Exceptions: `favicon.*`; `digrab-icon-<size>px.png`; `digrab-<name>.png` and `digrab-app-icon-field.svg` in `App-icons`; `digrab-userscript-icon-*`; `*-16px-hand-drawn.*`; small lockups `digrab-lockup-horizontal-small-<tile height>px-<on-light|on-dark>[-2x].<ext>`; previews `<artwork name>-preview.png`.

## Formats

- **SVG**: logos, icons and avatars are outlined, with flat groups, no masks, no filters, no nested SVG and one `<title>`.
- **PDF-RGB**: vector, one page cut to the artwork. **PDF-CMYK**: the same artwork written with the values in the color table below, not converted through a profile. Black is `0 0 0 1 k` and white is `0 0 0 0 k`, so one-color files print with one ink. Ink and Night have no CMYK value: wherever a variant uses them (Ink: the word in on-light lockups, the `ink` wordmark and the reversed-on-light tile; Night: the reversed-on-dark glyph), the CMYK file uses Black K100. The files carry no ICC profile and no Pantone value.
- **EPS**: flat vector artwork in RGB; the `black` and `white` files are DeviceGray. No CMYK, no embedded images.
- **PNG**: transparent, sRGB, for `02_Logo`, the favicon and userscript icons, the README hero (rounded corners) and the product panels. Previews, app icons, avatars and social cards are opaque.
- **16 px symbols** (`*-16px-hand-drawn.*`, `digrab-icon-16px.png`, the 16 px layer of `favicon.ico`, `digrab-userscript-icon-16px.png`) are pixel drawings. From 32 px up, PNGs are vector renders.
- **App icons**: a full-bleed Digrab Blue square with the circle-tile glyph; the platform applies its own mask. The glyph stays inside the central 80 % circle that maskable icons require.
- **Layered files** (`05_Social`, `06_README-Hero`), the same tree in SVG and PSD: Background; Lighting (group, one layer per light); Strands (group, one layer per strand); Product panel; Lockup (group: Symbol, Wordmark, Tagline; the header has no tagline). The centered card and the post split Strands into Left and Right sub-groups. The product panel is a bitmap, all type is outlined. The PSD is 8-bit RGB with layer groups, one raster layer per leaf and a merged composite. The ground is Night (`#0D1117`); strands and light use Sky Blue (`#93C5FD`).
- **Motion**: `digrab-symbol-converge-512px.webm` (VP9 with alpha, 512 x 512, 60 fps, 2 s), the GIF at about 30 fps, and `digrab-symbol-converge.html`, which draws the symbol in CSS and has one inline click handler that replays it.

## One-color variants

- `black`: the whole artwork in black (K100 in CMYK). The symbol is a black tile with the glyph in white.
- `white`: the whole artwork in white with the glyph painted black (K100), so it reads as a knockout on a black ground (`#000000`), where the previews show it. On a dark page that is not black, use a `*-on-dark` variant. The white wordmark has no knockout and works on any dark ground; `Previews/Wordmarks` shows it on black and, as `*-white-on-dark-preview.png`, on Night.
- The `black` wordmark is `#000000`, like the symbol and lockups. The `ink` wordmark is `#15171C` in RGB and K100 in CMYK.

## Palette

<img src=".github/readme/palette.png" alt="Digrab color palette" width="100%">

| Name | HEX | RGB | CMYK |
|---|---|---|---|
| Digrab Blue | `#2563EB` | 37 99 235 | 84 66 0 0 |
| Light Blue | `#60A5FA` | 96 165 250 | 58 30 0 0 |
| Pale Blue | `#BFDBFE` | 191 219 254 | 22 7 0 0 |
| Sky Blue | `#93C5FD` | 147 197 253 | 42 17 0 0 |
| Ink | `#15171C` | 21 23 28 | none (prints as Black) |
| Night | `#0D1117` | 13 17 23 | none (prints as Black) |
| Cloud | `#E7E9EE` | 231 233 238 | 7 6 3 0 |
| Slate | `#9AA3B2` | 154 163 178 | 43 32 23 0 |
| Slate 600 | `#57606A` | 87 96 106 | 0 0 0 70 |
| Mist | `#D0D7DE` | 208 215 222 | 0 0 0 20 |
| Haze | `#F3F4F6` | 243 244 246 | 0 0 0 5 |
| White | `#FFFFFF` | 255 255 255 | 0 0 0 0 |
| Black | `#000000` | 0 0 0 | 0 0 0 100 |

## Previews

`02_Logo/Previews/{Lockups,Symbols,Wordmarks}` has one PNG for every SVG in `02_Logo` except the 16 px hand-drawn ones (59 files). Each shows the artwork centered and uncropped on its ground: white, Night, Digrab Blue (`swapped-on-blue`) or black (the one-color `white` files). Files of one layout share a canvas and a scale. Previews are opaque and are not artwork.

## License

Mona Sans is licensed under the SIL Open Font License 1.1 (`08_Fonts`). The Digrab name, symbol and artwork belong to the owner.
