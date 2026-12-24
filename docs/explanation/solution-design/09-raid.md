# 9. RAID

Risks, assumptions, issues and dependencies. Decisions are in [08-decisions.md](08-decisions.md).

## Risks

- The Python engine may make a different world from the same seed, so a seed picked today may not last.
- The map code is in `public/atlas`, in `design-reference/` and inlined in its preview page. The copies can drift.
- Six books are not started, with only spare time (C1).

## Assumptions

- Ranking land by height gives a believable world on any seed. Not tested.
- One static map is enough for the other books to point to.

## Issues

- Visitors can roll any seed on the live site, while the target is one map (D7). No seed is chosen yet.
- The home page marks Terrae "Soon", though its page is live.
- The renderer writes fixed colours, while its spec asks for colours a theme can change.
- While magic shows as winds, its layer covers the hexes, so pointing at them names nothing.
- The turning crest and scroll cue, and smooth scrolling, ignore the reduced-motion setting (N4).
- The repository has no tests.
- "Kinesis" is a placeholder name. "Motus" is the other candidate.
- What the backend on the VM should do first is not decided.
- What counts as a what-if, and how one is recorded, is not designed yet.

## Dependencies

- Claude Design's choice of how terrain is drawn on the fixed map.
- GitHub Actions and Pages, to publish the site.
