---
# Graphic Realism — Slidev Starter
# A sterile, mil-spec, Marathon-inspired deck system.
# Copy this whole directory, edit slides below, run: npm i && npx slidev
theme: seriph
title: DECK TITLE HERE
info: One-line info string
class: cover
highlighter: shiki
transition: slide-left
mdc: true
fonts:
  sans: Space Grotesk
  mono: JetBrains Mono
  serif: Space Grotesk
---

<!--
=========================================================
COVER SLIDE
=========================================================
Three-column grid: orange left stamp · bone center · blue right halftone.
RULES:
  - Keep all HTML on its own lines, NO blank lines inside the cover-grid
    (markdown-it ends HTML blocks at blank lines and mangles the content).
  - Replace SYM/26 with your own short stamp text.
  - Title block fits 4 lines max at default size.
-->

<div class="cover-grid">
<div class="cover-left"><div class="gr-stamp-vert acid">SYM<br/>26</div></div>
<div class="cover-main">
<div class="cover-meta-top"><span class="gr-tag">ID MODULE 3.2</span><span class="gr-tag alt">ALPHA</span><span class="gr-tag">SN-C MOD 00000</span></div>
<div class="cover-title"><div class="cover-h1">YOUR<br/>DECK<br/>TITLE<br/>HERE</div></div>
<div class="cover-sub">One-sentence subtitle. <strong>Bold the proper nouns</strong> for color pops.</div>
<div class="cover-meta-bot">
<div><div class="gr-tag">'01 SET</div><div class="cover-meta-val">YOUR NAME // TEAM</div></div>
<div><div class="gr-tag">DATE</div><div class="cover-meta-val">YY.MM.DD</div></div>
<div><div class="gr-tag">VENUE</div><div class="cover-meta-val">VENUE NAME</div></div>
<div class="gr-matrix"></div>
</div>
</div>
<div class="cover-right"><div class="cover-right-inner"></div></div>
</div>

---

<!--
=========================================================
STANDARD CONTENT SLIDE
=========================================================
PATTERN: H1 + hairline rule + content + (optional pull quote)
- H1 auto-styles with stamped Archivo Black + orange underbar
- Use <div class="gr-rule"></div> for hairline divider after H1 if you want one
- Body copy stays in regular markdown
- Use **bold** (renders blue) and *italic* (renders orange) for emphasis
-->

# Section Title

<div class="gr-rule"></div>

This is body copy. **Bold = blue accent.** *Italic = orange accent.*
Inline `code` chips are ink-on-bone for accessibility.

- Square ink bullets render automatically
- Keep lines short — 3-second billboard test
- Whitespace is a feature, not a bug

> SHORT PULL QUOTE.<br/>USE LINE BREAKS.

---

<!--
=========================================================
TWO-COLUMN GRID
=========================================================
Use Tailwind grid utilities. col-span splits 12.
Wrap blocks in .gr-panel for hairline-bordered cards.
-->

# Two-Column Layout

<div class="gr-rule"></div>

<div class="grid grid-cols-12 gap-6 mt-3">

<div class="col-span-7">

Left column gets the body. Use this for prose, bullets, the main argument.

- Point one
- Point two
- Point three

</div>

<div class="col-span-5">
<div class="gr-panel">
<div class="gr-tag mb-2">SIDE PANEL</div>
<div class="text-sm leading-5">
Right column gets a sidebar — mil-spec ID card,<br/>
data readout, or ASCII art.<br/>
Looks like a Marathon inventory screen.
</div>
</div>
</div>

</div>

---

<!--
=========================================================
NUMBERED PANEL LIST (steal-these slide pattern)
=========================================================
Each row is a hairline-bordered .gr-panel with an orange numbered tag.
-->

# Numbered Action List

<div class="gr-rule"></div>

<div class="grid grid-cols-1 gap-2 mt-3">
<div class="gr-panel"><span class="gr-tag alt mr-2">01</span> First action item — keep it punchy.</div>
<div class="gr-panel"><span class="gr-tag alt mr-2">02</span> Second action item.</div>
<div class="gr-panel"><span class="gr-tag alt mr-2">03</span> Third action item.</div>
<div class="gr-panel"><span class="gr-tag alt mr-2">04</span> Fourth action item.</div>
<div class="gr-panel"><span class="gr-tag alt mr-2">05</span> Fifth action item.</div>
</div>

---

<!--
=========================================================
EDITORIAL TABLE
=========================================================
Tables auto-style with hairline rules. Keep columns to 2-3.
-->

# Editorial Table

<div class="gr-rule"></div>

| KEY | VALUE |
|---|---|
| First row | Description |
| Second row | Description |
| Third row | Description |
| Fourth row | Description |

> KEY TAKEAWAY GOES HERE.

---

<!--
=========================================================
MERMAID FLOWCHART
=========================================================
Always use the themeVariables block below — it forces bone/ink palette.
Scale 0.6-0.8 keeps wide chains on-screen.
-->

# Process Diagram

<div class="gr-rule"></div>

```mermaid {scale: 0.7, theme: 'base', themeVariables: { primaryColor: '#ece7dc', lineColor: '#0a0a0a', primaryTextColor: '#0a0a0a', primaryBorderColor: '#0a0a0a', secondaryColor: '#ece7dc', tertiaryColor: '#ece7dc', edgeLabelBackground: '#ece7dc' }}
flowchart LR
  A[STEP 1] --> B[STEP 2]
  B --> C{DECISION}
  C -- yes --> D[STEP 3]
  C -- no --> E[ALT]
```

---

<!--
=========================================================
SLIDE WITH VERTICAL STAMP (balances whitespace)
=========================================================
Use this when the right side feels empty. Stamp text reads bottom-up.
Variants: .acid (green bg), .orange (orange bg), or no modifier for plain ink.
-->

# Slide With Stamp

<div class="gr-rule"></div>

<div class="grid grid-cols-12 gap-6 mt-3">

<div class="col-span-9">

Body copy on the left. The vertical stamp on the right anchors the
composition and matches the Marathon mil-spec language.

- Use stamps sparingly — 1 in 4 slides max
- Two letters / one word works best
- Break long words across two lines: `MEM<br/>ORY`

</div>

<div class="col-span-3 flex justify-end">
<div class="gr-stamp-vert">KEY<br/>WORD</div>
</div>

</div>

---
class: cover
---

<!--
=========================================================
CLOSING SLIDE (mirrors cover)
=========================================================
Same structure, different copy.
-->

<div class="cover-grid">
<div class="cover-left"><div class="gr-stamp-vert acid">END<br/>26</div></div>
<div class="cover-main">
<div class="cover-meta-top"><span class="gr-tag">FINAL FRAME</span><span class="gr-tag alt">DISCUSSION</span></div>
<div class="cover-title"><div class="cover-h1">QUESTIONS?</div></div>
<div class="cover-sub">Closing line or call-to-action.</div>
<div class="cover-meta-bot">
<div><div class="gr-tag">CONTACT</div><div class="cover-meta-val">YOUR NAME // CHANNEL</div></div>
<div class="gr-matrix"></div>
</div>
</div>
<div class="cover-right"><div class="cover-right-inner"></div></div>
</div>
