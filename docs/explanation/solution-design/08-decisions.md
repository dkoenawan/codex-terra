# 8. Decisions

Rows dated before December 2026 come from planning talks and the [design handoffs](../../../design-reference/HANDOFF.md).

| | Chosen | Rejected | Why | What it costs | Status |
|---|---|---|---|---|---|
| **D1** | A hub and a page for each book, on one design system | Not recorded | Not recorded | A new page for every book | Agreed 2026-05-29 |
| **D2** | An Astro static site on GitHub Pages | Other web frameworks | It suits a mostly static site | No server side | Proposed 2026-12-24 |
| **D3** | Twelve schools of magic in four triads | Necromancy and Divination as schools, Restoration on its own | Categories that do not overlap | Cut arts have no school | Agreed 2026-05-23 |
| **D4** | Physics first, magic derived from the land | Magic shaping the terrain | Geography should influence magic, not the reverse | Magic on the land needs a dated event | Agreed 2026-05-31 |
| **D5** | Four blended affinity fields, one for each triad | A country for each kind of magic | Attunement is a gradient, not a border | Four layers to draw legibly | Replaced by D6, 2026-06-07 |
| **D6** | One mana field with no kinds: the Winds of Magic | The four fields of D5 | Mana is a fuel with stronger and weaker pockets | The land cannot say which school it favours | Agreed 2026-06-07 |
| **D7** | Publish one baked map and generate only at the author's desk | Python files only, generating at build, or for each visitor | Freedom to play, with a fixed map once published | The generator and the site are two paths | Agreed 2026-05-31 and 2026-12-24 |
| **D8** | An engine in Python 3.12 and numpy | TypeScript throughout, or Python then a port | The author is at home in Python | Two languages, and the JavaScript engine to port | Agreed 2026-05-31 |
| **D9** | Tune worlds in a local FastAPI page | A reloading preview, or Streamlit | See the map in a browser and try its visuals | More scaffolding | Agreed 2026-05-31 |
| **D10** | World data as columns for fields, lists for features, and metadata | A record for each hex, or columns only | It fits both smooth fields and rare features | Two shapes to document | Agreed 2026-05-31 |
| **D11** | One repository with `/engine` and `/site` | A separate engine that commits its output | Not recorded | The site files move | Agreed 2026-06-01 |
| **D12** | A linear pipeline now, composable later | Composable from the start | Composing is later scope | Added steps may need rework (proposed) | Agreed 2026-06-01 |
| **D13** | The land reads first, and magic is a layer to switch on | Magic colours filling every hex | Terrain types could not be told apart | Magic is easy to miss (proposed) | Agreed 2026-06-01 |
| **D14** | Claude Chat for approach, Design for the look, Code for the build | Not recorded | Clear roles stop them overriding each other | Handoff documents between them | Replaced by D16, 2026-12-24 |
| **D15** | Use a backend on the shared VM, and much more of it | Static for good | The VM is there, shared with other projects | A server to run and secure (proposed) | Agreed 2026-12-24 |
| **D16** | Claude Project for approach, Design for the look, Code for the build | Claude Chat for approach (D14) | Not recorded | Handoff documents between them (proposed) | Agreed 2026-12-24 |
| **D17** | Describe the domain and technical architecture apart | One technical drawing | The world has an architecture of its own | Two drawings to keep true (proposed) | Agreed 2026-12-24 |
