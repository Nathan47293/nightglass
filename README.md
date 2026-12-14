# Nightglass

Nightglass is a dark design language: a near-black ground, glass cards, white figures, cyan for
good and orange for bad. It is one CSS file of design tokens (custom properties), ten rules, and a
demo page that shows every token in use.

## What it looks like

- **The ground** is near-black (`#0b0b0e`), never pure black, under a soft diagonal gradient. Two
  large, blurred blooms sit behind everything, one cyan and one cool white, and drift slowly. A
  faint grain keeps the dark from looking flat.
- **Cards are glass:** a translucent dark fill with a soft top highlight, a blur of whatever is
  behind, a 1px hairline edge that is brighter at the top, and a long, soft shadow.
- **Figures are white,** in Outfit Light with tight letter spacing, at four sizes: a page's
  headline figure, a card's main figure, one of a row, and a small figure for dense cards.
- **Words are Manrope,** at four levels of white: primary, secondary, muted and label.
- **Colour carries meaning.** Cyan (`#22d3ee`) is good news, live, or the accent. Orange
  (`#ed652b`) is bad news, waiting, or an error. A figure is never coloured: a cyan or orange pill
  beside it says which way it went. Charts use five more colours (gold, green, violet, rose and
  slate) for categories that are neither good nor bad, each also named in a legend.
- **Selection is flat.** The current nav item and the chosen segment of a switch take a faint
  white fill, and the current page adds a short cyan tick. No glow, no shadow, no raise.
- **The cursor is native:** a CSS cursor shaped as a near-white dart with a cyan edge, filled cyan
  over anything that can be pressed. Nothing trails the pointer.
- **Quiet by rule:** no dotted or dashed lines, no box that scrolls inside the page, every
  animation off for viewers who ask for reduced motion, and every screen works at phone width.

Open `index.html` in a browser to see each piece at desktop and phone width.

## What is in it

| File | What it holds |
| --- | --- |
| `nightglass.css` | Every token: ground, glass, text, lines, good and bad, chart colours, radius, type, motion, focus and cursor. |
| `DESIGN.md` | The ten rules, the contrast figures, and how to use the tokens, with code. |
| `index.html` | One demo page with placeholder content. |

## How to use it

1. **Add the tokens.** Copy `nightglass.css` into your project, or import it, before your own CSS:

   ```css
   @import "./nightglass.css";
   ```

   or, in HTML:

   ```html
   <link rel="stylesheet" href="nightglass.css">
   ```

2. **Bundle the fonts with your app,** so no visitor's address goes to a font host. With
   [@fontsource](https://fontsource.org):

   ```sh
   npm install @fontsource/manrope @fontsource/outfit
   ```

   ```js
   import "@fontsource/manrope/400.css";
   import "@fontsource/manrope/500.css";
   import "@fontsource/manrope/600.css";
   import "@fontsource/manrope/700.css";
   import "@fontsource/outfit/300.css";
   import "@fontsource/outfit/400.css";
   import "@fontsource/outfit/600.css";
   ```

   With Next.js, `next/font` downloads the fonts at build time and serves them from your own
   domain. Point the two family tokens at its variables, after `nightglass.css` loads:

   ```js
   import { Manrope, Outfit } from "next/font/google";
   const manrope = Manrope({ subsets: ["latin"], variable: "--font-manrope" });
   const outfit = Outfit({ subsets: ["latin"], weight: ["300", "400", "600"], variable: "--font-outfit" });
   // <html className={`${manrope.variable} ${outfit.variable}`}>
   ```

   ```css
   html {
     --sans: var(--font-manrope), system-ui, sans-serif;
     --figure: var(--font-outfit), var(--font-manrope), system-ui, sans-serif;
   }
   ```

3. **Follow the rules.** [DESIGN.md](DESIGN.md) has the ten rules and the patterns for the ground,
   a glass card, a figure, flat selection, the focus ring and the cursor.

## Fonts

Nightglass is drawn for Manrope (words) and Outfit (figures). Both are released under the SIL Open
Font License 1.1. No font files are included in this repository: install them through @fontsource
or `next/font`, which carry the fonts and their licence. The demo page loads them from jsDelivr only
so that it opens on its own; an app should bundle them.

## Licence

Licence: see LICENSE.

Designed and built by Nathaniel Ayoub at Dalatea.
