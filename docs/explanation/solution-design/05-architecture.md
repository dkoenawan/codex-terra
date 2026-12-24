# 5. Architecture

**Codex Terra has two architectures: the domain, which is the world itself, and the technical, which is the software that shows it.**

## Domain architecture

The world rests on three groundings.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="drawings/05-domain-dark.svg">
  <img alt="Physics shapes the land and stirs the Winds of the magic system. A planned what-if is a rare, dated change that magic makes to the land." src="drawings/05-domain-light.svg">
</picture>

| Grounding | What it settles | Lives in | Status |
|---|---|---|---|
| **Physics** | Land, climate, biomes and rivers | Terrae and the map engine | partly |
| **Magic system** | Twelve schools in four triads, and the strength of the Winds | Arcana and the map engine | partly |
| **What-ifs** | What would follow if something were otherwise, worked through (proposed) | Not designed yet | planned |

## Technical architecture

**It is a static site: copy and one design system are built into pages, and scripts add the quiz, the map and small effects in the reader's browser.** Claude Code builds every part, Claude Design decides how it looks, and the author decides what goes in.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="drawings/05-parts-dark.svg">
  <img alt="Content and the design system go into Astro pages, which are deployed to GitHub Pages and load the page scripts. The scripts call the JavaScript map engine, which a planned Python engine is to replace." src="drawings/05-parts-light.svg">
</picture>

Each page shares one base stylesheet, themed by its domain. The copy for books, schools, triads and the quiz is kept apart from the pages. Pages are built ahead, and the map engine's numbers are kept apart from how they are drawn.

A backend is available on the author's shared VM (C3), and nothing in this repository deploys to it yet. The map engine in the browser is a stand-in. The planned Python engine bakes one map ahead of time, and the repository is to split into `/engine` and `/site`. The original specs and prototypes are in [`design-reference/`](../../../design-reference/HANDOFF.md).
