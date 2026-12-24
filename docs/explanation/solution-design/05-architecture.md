# 5. Architecture

**Codex Terra is a static site: copy and one design system are built into pages, and scripts add the quiz, the map and small effects in the reader's browser.** Claude Code builds every part, Claude Design decides how it looks, and Daniel decides what goes in.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="drawings/05-parts-dark.svg">
  <img alt="Content and the design system go into Astro pages, which are deployed to GitHub Pages and load the page scripts. The scripts call the JavaScript map engine, which a planned Python engine is to replace." src="drawings/05-parts-light.svg">
</picture>

A backend is available on Daniel's shared VM (C3), and nothing in this repository deploys to it yet. The map engine in the browser is a stand-in. The planned Python engine bakes one map ahead of time, and the repository is to split into `/engine` and `/site`. The original specs and prototypes are in [`design-reference/`](../../../design-reference/HANDOFF.md).
