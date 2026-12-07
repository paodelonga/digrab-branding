# Digrab brand kit

Version 1.0, December 2026

Symbol, wordmark, lockups, icons, avatars and templates for **Digrab** ("Direct Grab"), a userscript that turns file-host part pages into direct download links.
The rules are in `01_Brand-Guidelines/Digrab-Brand-Guidelines-v1.0.pdf` (the contents, bookmarks and cross-references are clickable). The same folder holds the color and type spec, a short PDF with the color values and the type settings.

## Which file for which use

| Use | File |
|---|---|
| Website, app, docs, README | `02_Logo/**/SVG`, with the PNG as fallback |
| Slides, documents, email | `02_Logo/**/PNG` (transparent, 512 to 2048 px; small lockups at 1x and 2x) |
| Commercial print | `PDF-CMYK` (vector, K100 for black), or `EPS` (RGB and gray, no CMYK); proof with the printer |
| Illustrator, Affinity, Figma, Inkscape | `PDF-RGB` (live paths) or `SVG` |
| A logo on a dark or colored page | the variant named for that ground: `primary-on-dark`, `swapped-on-dark`, `reversed-on-dark`, `swapped-on-blue`. The `white` symbol and lockups are for a black ground only; the white wordmark works on any dark ground (see One-color variants) |
| Small headers and footers | `02_Logo/Lockup/Small` (tile 20, 24 and 32 px) |
| Browser tab, bookmarks | `03_Icons/Favicon`: `favicon.ico`, `favicon.svg`, PNG 16 to 512 px |
| Home screen, PWA | `03_Icons/App-icons`: Apple touch 180 px, Android 192 px, 512 px maskable, 1024 px |
| Tampermonkey, Violentmonkey | `03_Icons/Userscript`: `@icon` 16 px, `@icon64` 64 px, compact SVG |
| Profile picture | `04_Avatars` (`circle-field-primary` is the default) |
| Social card, header, post, README hero | `05_Social`, `06_README-Hero`: the PNG to use, the layered SVG or PSD to edit |
| The product panel | `07_Product-UI` |
| Animated symbol | `09_Motion`: WebM with transparency, GIF, HTML |
| Seeing a logo variant on its ground | `02_Logo/Previews` |

## Contents

```
01_Brand-Guidelines/   guidelines and color and type spec (PDF)
02_Logo/
  Symbol/{Squircle,Circle}/{SVG,PDF-RGB,PDF-CMYK,EPS,PNG}
  Lockup/{Horizontal,Stacked,Horizontal-Di-accent,Horizontal-Circle}/{SVG,PDF-RGB,PDF-CMYK,EPS,PNG}
  Lockup/Small/{SVG,PNG}
  Wordmark/{SVG,PDF-RGB,PDF-CMYK,EPS,PNG}
  Previews/{Lockups,Symbols,Wordmarks}   one preview for every SVG, on its ground
03_Icons/{Favicon,App-icons,Userscript}
04_Avatars/{SVG,PNG}
05_Social/{SVG-layered,PSD-layered,PNG}   stacked and centered cards, header 1500 x 500, post 1080 x 1080
06_README-Hero/{SVG-layered,PSD-layered,PNG}
07_Product-UI/         the two panel states, 3x captures
08_Fonts/              Mona Sans (variable) and its license
09_Motion/             symbol animation: WebM, GIF, HTML
```

## Names

`digrab-<asset>-<layout>-<variant>[-<size>].<ext>`, lowercase, hyphens. Examples: `digrab-symbol-squircle-primary-rgb.pdf`, `digrab-lockup-horizontal-primary-on-dark-1024px.png`, `digrab-wordmark-white.svg`.

- Symbol variants: `primary`, `swapped`, `black`, `white`, `reversed-on-light`, `reversed-on-dark`, `glyph-blue`, `glyph-light-blue` (the last two are squircle only).
- Lockup variants name their ground: `primary-on-light`, `primary-on-dark`, `swapped-on-blue`, `swapped-on-dark`, `reversed-on-light`, `reversed-on-dark`, plus `black` and `white`. Di-accent lockups exist for the first four; circle lockups for `primary-on-light`, `primary-on-dark`, `black` and `white`.
- The size in a PNG name is the width in px (symbols and avatars: the side of the square). `-rgb.pdf` and `-cmyk.pdf` name the color model.
- Wordmark cuts: `digrab-wordmark-*` (square dot), `digrab-wordmark-round-dot-*`, `digrab-wordmark-small-*` (looser spacing for small sizes); colors `black` (`#000000`), `ink` (`#15171C`, for text on light pages), `white`, `blue`. Each has PNG at 512, 1024 and 2048 px.
- Exceptions to the pattern:
  - `favicon.ico`, `favicon.svg`
  - `03_Icons/Favicon/PNG/digrab-icon-<size>px.png`
  - `03_Icons/App-icons/digrab-<name>.png` and `digrab-app-icon-field.svg`
  - `03_Icons/Userscript/digrab-userscript-icon-*`
  - `*-16px-hand-drawn.*` (the 16 px symbols, see Formats)
  - small lockups: `digrab-lockup-horizontal-small-<tile height>px-<on-light|on-dark>[-2x].<ext>`, where the number is the tile height in px at 1x
  - previews: `<artwork name>-preview.png`

## Formats

- **SVG**: logos, icons and avatars are outlined (no live text, no external fonts), flat groups, no masks, no filters, no nested SVG, one `<title>` each.
- **PDF-RGB**: vector, DeviceRGB, one page cut to the artwork. **PDF-CMYK**: the same artwork in DeviceCMYK, written with the values of the color table below, not converted through a profile. Black is `0 0 0 1 k` (K100) and white is `0 0 0 0 k`, so the one-color files print with one ink. Ink and Night have no CMYK value; wherever a variant uses them (Ink: the word in on-light lockups, the `ink` wordmark and the reversed-on-light tile; Night: the reversed-on-dark glyph), the CMYK file uses Black K100 instead. There is no ICC profile or Pantone value in the files; proof with the printer.
- **EPS**: flat vector artwork. Colors are RGB; pure black and white (the `black` and `white` files) are DeviceGray, `0 g` and `1 g`. No CMYK, no embedded images.
- **PNG**: the PNGs in `02_Logo`, the favicon and userscript icons, the README hero (rounded corners) and the product panels have a transparent background, sRGB. Previews, app icons, avatars and the social cards are opaque.
- **16 px symbols** (`*-16px-hand-drawn.*`, `digrab-icon-16px.png`, `favicon.ico` 16 px layer, `digrab-userscript-icon-16px.png`) are pixel drawings, not scaled vectors. 32 px and larger are vector renders.
- **App icons**: a full-bleed Digrab Blue square with the circle-tile glyph, no rounded corners; the platform applies its own mask. The glyph stays inside the central 80 % circle that maskable icons require. Opaque.
- **Layered files** (`05_Social`, `06_README-Hero`), the same tree in the SVG and the PSD: Background; Lighting (group, one layer per light); Strands (group, one layer per strand); Product panel; Lockup (group: Symbol, Wordmark, Tagline; the header has no tagline). The centered card and the post split Strands into Left and Right sub-groups. The product panel is a bitmap; everything else is vector in the SVG, and all type is outlined. The PSD is 8-bit RGB with real layer groups, one raster layer per leaf, and a merged composite. The compositions use Night (`#0D1117`) as the ground and Sky Blue (`#93C5FD`) for the strands and the light.
- **09_Motion**: `digrab-symbol-converge-512px.webm` (VP9 with alpha, 512 x 512, 60 fps, 2 s), the GIF at about 30 fps, and `digrab-symbol-converge.html`, which draws the symbol with CSS and contains one small inline script (a click handler) that replays the animation.

## One-color variants

- `black`: the whole artwork in black (K100 in the CMYK file). The symbol is a black tile with the glyph in white.
- `white`: the whole artwork in white, with the glyph painted black (K100) so that it reads as a knockout. For the symbol and lockups, use it on a black ground (`#000000`); the previews show it there. On a dark page that is not black, use the `*-on-dark` variant. The `white` wordmark has no knockout, so it works on any dark ground; `02_Logo/Previews/Wordmarks` shows it on black and, as `*-white-on-dark-preview.png`, on Night.
- The wordmark `black` files are `#000000` like the symbol and lockups. The wordmark `ink` files are Ink (`#15171C`) in RGB and print as K100 in CMYK.

## Colors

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
| White | `#FFFFFF` | 255 255 255 | 0 0 0 0 |
| Black | `#000000` | 0 0 0 | 0 0 0 100 |

## Previews

`02_Logo/Previews/{Lockups,Symbols,Wordmarks}` holds one PNG for every SVG in `02_Logo` except the 16 px hand-drawn ones (59 files). Each shows its artwork centered and uncropped on the ground the variant is made for: white, Night, Digrab Blue (`swapped-on-blue`), or black (the one-color `white` files). The white wordmarks have a second preview on Night. A family shares one canvas and one scale, so files of the same layout compare directly. Previews are opaque and are not artwork.

## Not included

- Native `.ai` and `.fig` files, which only Illustrator and Figma can save: open the PDF or SVG.
- Live text in the layered files.
- Pantone: a match needs a physical swatch book and a library license.

## Rights

The Digrab name, symbol and artwork are reserved by the owner; no trademark search has been made. Mona Sans is licensed under the SIL Open Font License 1.1 (`08_Fonts`).
