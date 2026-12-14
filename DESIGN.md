# Nightglass design rules

Nightglass is a dark-only design language: a near-black ground with two slow blooms and faint
grain, glass cards with a hairline edge, white figures in Outfit, Manrope for the words, cyan for
good and orange for bad. Every shared value is a CSS custom property in
[nightglass.css](nightglass.css); [index.html](index.html) shows each one in use.

## Rules

1. **Near-black, never `#000`.** The page is `--bg` (`#0b0b0e`) under the `--ground` gradient.
   Pure black kills the glass and the blooms, which need a little light to show.
2. **Big numbers are white, in Outfit.** Light (`--figure-weight`), tight (`--figure-tracking`), at
   one of four sizes (`--figure-xl` to `--figure-s`). A figure is never cyan or orange: the pill or
   the words beside it say whether it is good news.
3. **Cyan means good, orange means bad.** Cyan (`--good`) is good news, live and the accent; orange
   (`--bad`) is bad news, waiting and errors. Nothing else wears them. Categories that are neither
   take the chart colours (`--chart-*`), and each is also named in text, a legend or a read-out.
4. **Selected nav items and switches are flat.** The current page and the chosen segment take the
   flat `--selected` fill (the current page adds a short cyan tick): no glow, no shadow, no raise.
5. **No dotted lines.** No dotted or dashed borders, rules, gridlines or chart lines.
6. **No nested scroll boxes: a page scrolls as one.** No panel, list, text box or pane has its own
   scrollbar, and nothing has a fixed height with overflow scrolling. A long list pages; a long text
   grows its box.
7. **Fonts are bundled with the app.** Manrope (`--sans`) and Outfit (`--figure`) are served by the
   app itself (`@fontsource` or `next/font`), so no visitor's address goes to a font host. The tokens
   carry only the family stacks.
8. **A native custom cursor, never a ring trailing the mouse.** The cursor is a CSS `cursor`
   (`--cur-a`, and `--cur-b` over what can be pressed), hotspot `3 3`. Nothing follows the pointer.
9. **Every motion respects reduced motion.** Animations sit under
   `prefers-reduced-motion: no-preference`; a viewer who asks for less motion gets none.
10. **Every screen is drawn at desktop and phone width.** The page never scrolls sideways at 390px.

Text contrast: white on `--bg` is 19.6:1, `--muted` 7.7:1 and `--label` 4.5:1, which is the
minimum; on a glass card `--label` falls just under it (4.49:1), so labels stay short and never
carry the only cue. Focus is always visible: a `--focus-width` cyan ring, `--focus-offset` from its
element.

## How to use the tokens

1. **Copy the file.** Put `nightglass.css` in your project unchanged. If you track where it came
   from, note the release or commit in a comment above the import.
2. **Load it first,** before your own CSS, so every rule can read the shared names:

   ```css
   @import "./nightglass.css";
   ```

3. **Bundle the fonts.** Install `@fontsource/manrope` and `@fontsource/outfit` (or use
   `next/font`) and import the weights you use: Manrope 400 to 700 for words, Outfit 300 to 600 for
   figures. The tokens only name the families.
4. **Build on the names, not the values.** A few patterns, all shown in `index.html`:

   ```css
   body {
     background: var(--bg);
     color: var(--text);
     font-family: var(--sans);
     cursor: var(--cur-a) 3 3, auto;
   }
   a, button { cursor: var(--cur-b) 3 3, pointer; }
   :focus-visible { outline: var(--focus-width) solid var(--focus); outline-offset: var(--focus-offset); }

   /* The fixed ground with its two blooms */
   .ground { position: fixed; inset: 0; z-index: -1; overflow: clip; background: var(--ground); }
   .bloom-a { background: radial-gradient(closest-side, var(--bloom-cyan), var(--good-wash) 58%, transparent); }
   .bloom-b { background: radial-gradient(closest-side, var(--bloom-cool), transparent); }

   /* A glass card with its hairline edge */
   .card {
     position: relative;
     border-radius: var(--radius-card);
     background: var(--glass);
     backdrop-filter: var(--glass-blur);
     box-shadow: var(--glass-shadow);
   }
   .card::before {
     content: "";
     position: absolute;
     inset: 0;
     padding: 1px;
     border-radius: inherit;
     background: var(--glass-edge);
     -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
     -webkit-mask-composite: xor;
     mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
     mask-composite: exclude;
     pointer-events: none;
   }

   /* A white figure */
   .figure {
     font-family: var(--figure);
     font-weight: var(--figure-weight);
     letter-spacing: var(--figure-tracking);
     font-size: var(--figure-l);
     color: var(--text);
   }

   /* Flat selection */
   .nav-item[aria-current="page"], .switch button[aria-pressed="true"] { background: var(--selected); }
   ```

5. **Alias while moving over.** An existing app may point its old names at these
   (`--accent: var(--good);`) and retire them at its own pace. A name the app already uses with
   another meaning is renamed, not aliased.
6. **Update on purpose.** A new version of `nightglass.css` reaches your app only when you copy it
   in again.
