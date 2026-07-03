---
name: bryl-minimal-design
description: Apply the bryl-minimal design language — a monochrome, typography-driven minimal aesthetic with halftone dot textures, pixel-font display headings, tiny uppercase monospace labels, soft large-radius cards, and full light/dark theming. Use this whenever building or restyling any web UI (portfolio, landing page, blog, dashboard, docs site, app screen, component) where the user wants a clean, minimal, monochrome, editorial, or terminal-inspired look — or whenever they mention "bryl-minimal", "my design system", or ask for something that "looks like bryllim.com". Works with any stack (plain HTML/CSS, Tailwind, React, Vue, etc.) — it describes the aesthetic in values, not code.
---

# bryl-minimal design language

A monochrome, typography-first aesthetic: true black on white, no accent color, texture from halftone dots instead of color, hierarchy from font choice instead of size extremes, and restrained but deliberate motion. It should feel like a well-set technical zine — quiet, precise, slightly playful.

This spec is technology-agnostic. Every rule is given as values and intent; implement it with whatever the project already uses (vanilla CSS, Tailwind, CSS-in-JS, a native toolkit's web view — anything). Never bolt on a new framework just to satisfy this skill.

## Philosophy — read this first

Three decisions drive everything else:

1. **No accent color.** Emphasis comes from inversion (black chip on white page, white text in black pill), from typography (switching to the pixel or mono font), and from texture (halftone dots). If you feel the urge to reach for blue or green, invert instead.
2. **Type does the talking.** Four font roles with sharply different personalities carry the hierarchy. Sizes stay modest; contrast comes from *which* font is used, its casing, and its tracking.
3. **Whitespace is structure.** Content lives in a narrow measure with generous vertical rhythm. Sections are separated by hairline rules and numbered labels, not by boxes or background tints.

## Color

The palette is strictly monochrome: a background, an ink, and a nine-step gray ramp between them. Both themes use the *same* semantic roles; dark mode is a re-mapping, not a redesign.

| Role | Light theme | Dark theme |
|---|---|---|
| Background | pure white `#ffffff` | near-black with a blue cast `#0c0c0f` |
| Ink (foreground) | true black `#0a0a0a` | off-white `#f4f4f5` |
| Gray 50 (faintest fill) | `#fafafa` | `#18181b` |
| Gray 100 (subtle fill) | `#f5f5f5` | `#1e1e22` |
| Gray 200 (hairlines, borders) | `#e9e9e9` | `#2a2a30` |
| Gray 300 (strong borders, scrollbar) | `#d4d4d4` | `#3a3a42` |
| Gray 400 (faint text, labels) | `#a3a3a3` | `#8a8a92` |
| Gray 500 (muted text) | `#737373` | `#a0a0a8` |
| Gray 600–950 | progressively darker grays toward ink | progressively lighter grays toward ink |

Usage rules:

- Body text is ink; secondary text is gray 500; tertiary/meta text is gray 400. Never go lighter than gray 400 for anything that must be read.
- Borders and dividers are gray 200 at one-pixel weight. Dividers are hairlines (1px lines), used generously to separate sections and grid cells.
- Filled surfaces are rare. When a card needs a fill, use gray 50 or a barely-there gradient from gray 50 down to the background.
- The one "loud" element allowed per view is an inverted chip: ink background, background-colored text (e.g. a featured badge). Use sparingly — it reads as the highest emphasis on the page.
- Text selection inverts: ink background, background-colored text.

**Theming mechanics (adapt to the stack):** store colors as semantic tokens (background, ink, gray-50…gray-950) that are swapped wholesale when a `dark` class or attribute is set on the document root, honoring three user choices: light, dark, and system (following the OS preference). If the platform supports storing color tokens as raw RGB channels so alpha can be applied at point of use, do that. Theme changes crossfade over half a second on background, text, and border colors. Persist the choice; default to system.
