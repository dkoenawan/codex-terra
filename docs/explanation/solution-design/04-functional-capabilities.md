# 4. Functional capabilities

Capabilities are grouped by domain, and every one works within the [constraints](02-problem-and-goals.md#constraints). [Technical capabilities](06-technical-capabilities.md) says what exists today.

| Domain | Looks after | Someone can | Goal it serves |
|---|---|---|---|
| **The Archive** | The record of the world | **F1** Read the Archive | G1 |
| | | **F2** Find their school | G1 |
| | | **F3** Survey a world | G2 |
| | | **F4** Add to the world | G1, G2 |
| | | **F5** Fix the one map | G3 |

## The Archive

### F1. Read the Archive

**What it can do:** move from the list of eight books into a written one, and open its entries.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="drawings/04-read-the-archive-dark.svg">
  <img alt="A reader opens the Archive, sees the eight books, chooses a written one, sees its page and opens an entry." src="drawings/04-read-the-archive-light.svg">
</picture>

| | It must | Also needs |
|---|---|---|
| **F1.1** | List all eight books and say which are written | T1, T3 |
| **F1.2** | Give each written book a page in its own colour | T2, T3 |
| **F1.3** | Open a full entry without leaving the page | T1, T5 |
| **F1.4** | Publish what has been merged | T4 |

**Also meets:** N1, N4, N6. **Patterns:** P4, P5.

### F2. Find their school

**What it can do:** take the Sorting Rite and learn which school of magic fits them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="drawings/04-find-your-school-dark.svg">
  <img alt="A reader answers six questions, the site totals the weights, and the reader sees the result, then opens the full entry or begins anew." src="drawings/04-find-your-school-light.svg">
</picture>

| | It must | Also needs |
|---|---|---|
| **F2.1** | Ask six questions, one at a time, and allow going back | T1, T5 |
| **F2.2** | Name a first and a second school | T1, T5 |
| **F2.3** | Lead from the result to the school's full entry | T1, T5 |

**Also meets:** N1, N4. **Patterns:** P5.

### F3. Survey a world

**What it can do:** make a world from a number, and read its land and its magic.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="drawings/04-survey-a-world-dark.svg">
  <img alt="A reader chooses or rolls a seed, the site derives the world, and the reader reads the map, changes how it is drawn or points at a hex." src="drawings/04-survey-a-world-light.svg">
</picture>

| | It must | Also needs |
|---|---|---|
| **F3.1** | Make the same world from the same seed | T6 |
| **F3.2** | Derive elevation, climate, biomes and rivers, then magic | T6 |
| **F3.3** | Switch how terrain is drawn, and show or hide magic | T5, T6 |
| **F3.4** | Name the biome, mana and position of a hex under the pointer ([not while magic shows as winds](09-raid.md#issues)) | T5, T6 |

**Also meets:** N1, N3, N5. **Patterns:** P1, P2.

### F4. Add to the world

**What it can do:** take an idea about the world to a published page.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="drawings/04-add-to-the-world-dark.svg">
  <img alt="The author raises an idea, Claude Project offers options, the author decides, Claude Design and Claude Code design and build it, the author reviews and merges, and the site is published." src="drawings/04-add-to-the-world-light.svg">
</picture>

| | It must | Also needs |
|---|---|---|
| **F4.1** | Offer options with trade-offs before an approach is chosen | T8 |
| **F4.2** | Leave the look to Claude Design and the build to Claude Code | T8 |
| **F4.3** | Keep the docs and decisions true in the same pull request | T8, T9 |
| **F4.4** | Publish only what the author merged | T4 |

**Also meets:** N2, N6, N7. **Patterns:** P1 to P5.

### F5. Fix the one map

**What it can do:** try worlds at the author's desk, choose one and publish it as the map of Terra.

Not built yet, so it has no journey. The plan is a local page over a Python engine that bakes the chosen world into the site (T7), as decided in [D7 to D10](08-decisions.md).

**Also meets:** N3, N6. **Patterns:** P1, P3.
