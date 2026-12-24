# 6. Technical capabilities

| Part | | Capability | Provided by | Supports | Status |
|---|---|---|---|---|---|
| Content | **T1** | Hold the world's copy as typed data | `src/data` | F1, F2 | live |
| Design system | **T2** | Theme each page by its domain | `codex.css` | F1 | live |
| Pages | **T3** | Build static pages | Astro | F1 | live |
| GitHub | **T4** | Publish on merge to `main` | Actions, Pages | F1, F4 | live |
| Page scripts | **T5** | Run the quiz, entries, map controls and effects | TypeScript in the browser | F1, F2, F3 | live |
| Map engine | **T6** | Derive a world from a seed and draw it | JavaScript in `public/atlas` | F3 | live, as a stand-in |
| Python engine | **T7** | Derive a world, tune it locally and bake one map | Python 3.12, numpy, FastAPI | F5 | planned |
| Agents | **T8** | Research, design and build | Claude Project, Design and Code | F4 | live |
| Checks | **T9** | Check the shape of the docs on each pull request | Trellis docs check | F4 | live |
