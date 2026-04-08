# Slidev — Graphic Realism

A sterile, mil-spec, Marathon-inspired Slidev starter. Designed for technical
presentations that need to look like an industrial UI rather than a deck.

## Design Philosophy

| Principle | Implementation |
|---|---|
| **3-second billboard test** (Duarte) | Each slide has one headline + one supporting move |
| **Whitespace as oxygen** (Reynolds) | Wide margins, hairline rules, generous padding |
| **High contrast = fast processing** | Ink on bone, WCAG AAA inline code chips |
| **Editorial hierarchy** | Stamped Archivo Black H1 + JetBrains Mono body |
| **Brutalist 2026** | Sharper details, harder shadows, mil-spec data chrome |
| **Marathon vocabulary** | Vertical stamps, registration crosshairs, data-matrix glyphs, mil-spec tags |

## Palette

```
--gr-bone:   #ECE7DC   /* paper background */
--gr-ink:    #0A0A0A   /* primary text */
--gr-orange: #FF5B1F   /* accent / italics / panel highlights */
--gr-blue:   #1320FF   /* strong text / links */
--gr-acid:   #C8FF2A   /* mil-spec tag bg / cover stamps */
```

## Typography

- **Display:** Archivo Black (H1, stamps, pull quotes)
- **UI:** Space Grotesk (H2/H3, accent labels)
- **Body & data:** JetBrains Mono (everything else)

H1 is rendered uppercase with an orange underbar. Pull quotes (`>`) are
auto-styled as massive Archivo Black billboards. Use `<br/>` to break them
across lines deliberately.

## Quickstart

```bash
cp -R /path/to/slidev-graphic-realism my-new-deck
cd my-new-deck
npm install
npm run dev
```

Edit `slides.md`. The whole design system lives in `style.css` — Slidev auto-loads it.

## Slide Patterns (see slides.md for working examples)

1. **Cover** — three-column grid (orange stamp · bone center · blue halftone), mil-spec tags, huge stamped headline, hairline-bracketed subtitle, bottom data row with pixel matrix
2. **Standard content** — H1 + hairline rule + body + optional pull quote
3. **Two-column** — `grid grid-cols-12 gap-6`, sidebar in `.gr-panel`
4. **Numbered panel list** — vertically stacked `.gr-panel` rows with `.gr-tag.alt` numbers
5. **Editorial table** — auto-styled with hairline rules, max 2-3 columns
6. **Mermaid flowchart** — always include the themeVariables block to force bone/ink palette
7. **Vertical stamp slide** — `.gr-stamp-vert` on the right to balance whitespace
8. **Closing** — mirror of cover with different copy

## Component Reference

| Class | Purpose |
|---|---|
| `.gr-tag` | Mil-spec data chip (acid on ink) |
| `.gr-tag.alt` | Inverted (ink on orange) |
| `.gr-tag.blue` | Bone on blue |
| `.gr-rule` | Hairline horizontal divider |
| `.gr-rule-thick` | 4px horizontal divider |
| `.gr-panel` | Hairline-bordered card on bone-2 fill |
| `.gr-panel-orange` / `.gr-panel-blue` / `.gr-panel-ink` | Solid color cards |
| `.gr-stamp-vert` | Vertical rotated wordmark (Archivo Black) |
| `.gr-stamp-vert.acid` / `.orange` | Tinted background variants |
| `.gr-matrix` | Pure-CSS data-matrix glyph (38×38) |
| `.gr-pixel` | Halftone dot pattern square |

## Markdown-it Gotchas

> **Don't put blank lines inside HTML blocks on the cover slide.**
> markdown-it ends HTML blocks at blank lines and starts treating
> indented HTML as code blocks. Keep cover-grid contents tight.

For the cover, all `<div>`s must be on their own lines with no blank lines
between siblings inside `cover-grid`. The starter `slides.md` shows the
exact pattern.

## Don'ts

- ❌ Don't add gradients beyond the cover dot grids
- ❌ Don't use soft shadows — only hard ink offsets (`box-shadow: 6px 6px 0 ink`)
- ❌ Don't introduce a fourth accent color
- ❌ Don't use bullets for more than 5 items per slide
- ❌ Don't put paragraphs longer than 2 lines on a slide
- ❌ Don't use stamps on every slide — they lose impact (max 1 in 3-4)

## Credits

Inspired by the visual language of Joseph Cross's Marathon (Bungie) art direction.
Mechanics ripped from Garr Reynolds' *Presentation Zen* and Nancy Duarte's *slide:ology*.
