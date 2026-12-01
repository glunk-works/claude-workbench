# Cursor — claude-workbench

**Now:** **Sprint 24** (cursor id `sprint-24`), status **implementing**, milestone 29 (*Follow-ups: host and script hardening*): no lanes live; #1366 waits on the maintainer's admin decision, the rest wait for the maintainer to say which is next. Milestone 34: way-of-working v0.42.0 is released and pinned; #1591 and the four cutovers remain, global-bootstrap (#1432) next.

**Just done (2026-11-30 to 2026-12-01, driver session, opus):**
- #1844 shipped as #1846 (`5b00a1d`); #1847 as #1848 (`91a4eff`); #1839 (driver conventions in lanes) as #1849 (`5b42399`).
- #1842 (`wow-publish` carries a cutover's template PR) as #1853 (`1579d6b`); its scratch run found a Dockerfile check defect, filed and fixed as #1856 / #1860 (`3f1f2fc`). A second scratch run on glunk-works/wb-ruleset-scratch published 4 single-parent commits as glunk-admin[bot] with matching blobs and opened scratch PR #16; the delete path is still untested.
- #1821 as #1857 (`fc7d5cf`), #1837 as #1855 (`0810489`).
- Released way-of-working v0.42.0 as #1861 (`fb41f08`, closes #1820); this repo's pin moved to v0.42.0 in #1863 (`281b31b`).
- plan-sprint: #1806, #1830, #1816 placed on milestone 29; #1850, #1851, #1852 on milestone 33; global-bootstrap (#1432) moved ahead of bedrock-serverless-rag (#1430) in milestone 34. The interim appendix in `.git/wow-handoff/bounty-infra-lessons.md` is removed.

**Next:** Driver work: ask the maintainer which comes next. Candidates: refresh milestone 34's description (Done and Lanes lines) on the maintainer's OK; start the global-bootstrap cutover (#1432) once its spec route and #1591's place are settled; triage the four reviewer findings issues #1854, #1858, #1859, #1862 with plan-sprint findings mode; on milestone 29, #1366 waits on the maintainer decision. Model: opus (architect).

**HITL Gate: OPEN** — the maintainer picks the next item; every milestone description write, spec and placement waits on the maintainer OK or reaction; #1366 required-checks is the maintainer admin call; every lane PR waits on the maintainer approval; nothing auto-starts a build here.

**Also waiting on the driver or the maintainer:**
- Milestone 34's description is stale: #1821, #1837, #1820, #1856 belong under Done and the Lanes line reads none. Milestone 33 still lists #1837 as a step.
- Scratch PR #16 and branch `scratch/wow-publish-template-1842` on wb-ruleset-scratch: the maintainer closes and deletes them in the browser. The staged `.git/wow-handoff/1842-*` and `spec-1842.md` copies go once the maintainer is done with them.
- Global-bootstrap (#1432): its repo needs the v0.42.0 pin and `lanes` declared; host tools reinstalled from a commit with #1860. #1430 (bedrock-serverless-rag) follows; every merge there starts a deploy whose `tofu-apply` must be rejected, and it is the first live use of `wow-publish`'s delete path.
- bounty-infra #161/#162 come after #164, with the maintainer's saved draft as reference only.
- The loop image (`scripts/loop/Dockerfile`) is still on `devcontainer-base` 1.6; offered: an issue for a hand bump.
- Carried from sprint 21 (details in `.ai/archive/sprint-21-next-steps.md`): #412's cutover; devcontainers follow-ups; #419's private record and the other out-of-repo follow-ups.

**Critic pass:** driver-shipped PRs carry their records in their bodies: #1846 docs-consistency, 2 rounds, converged; #1848 docs-consistency 2 rounds and security-critic 3 rounds, converged; #1861 docs-consistency, 1 round, no defects. Lane PRs ran their own critic passes (records in their PR bodies). No second-opinion round was attempted.

**Pointers:** [docs/decisions.md](../docs/decisions.md) · sprint plan: [milestone 29](https://github.com/glunk-works/claude-workbench/milestone/29) · [.ai/parked/](parked/)
