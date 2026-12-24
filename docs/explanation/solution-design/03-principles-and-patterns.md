# 3. Principles and patterns

**Every capability follows these, within the [constraints](02-problem-and-goals.md#constraints).** Trellis's [principles and patterns](https://github.com/dkoenawan/trellis/blob/main/docs/explanation/solution-design/03-principles-and-patterns.md) apply too, so only this project's own are listed.

## Principles

| Principle | What it means | What it rules out |
|---|---|---|
| Ground it in logic and physics | An invented thing is a working system with stated rules | Hand-waving |
| Physics first, magic second | The land is worked out first, and it stirs magic, not the reverse | Magic shaping terrain, except as a rare dated event |
| Categories do not overlap | A list of kinds is complete, and each thing fits one | Two schools of magic that cover the same working |
| Each agent keeps its own call | Chat decides the approach, Design the look, Code the build | Research or code overriding a design choice |

## Patterns

| | Pattern | What it means here |
|---|---|---|
| **P1** | One design system | Every page shares one base stylesheet, and a book's colour follows from its domain |
| **P2** | Copy as data | The copy for books, schools, triads and the quiz is kept apart from the pages that show it |
| **P3** | Static first | Pages are built ahead. Scripts run only where something must move |
| **P4** | World apart from looks | The engine produces numbers, and the renderer draws them |
