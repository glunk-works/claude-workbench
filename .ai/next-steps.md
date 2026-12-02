# Cursor — claude-workbench

**Now:** **Sprint 24** (cursor id `sprint-24`), status **implementing**, milestone 29 (*Follow-ups: host and script hardening*): no lanes live; #1366 waits on the maintainer's admin decision, #1865 and #1866 wait on the maintainer's reaction before their specs, the rest wait for the maintainer to say which is next. Milestone 34: global-bootstrap (#1432) is cut over and closed; #1591, #1430, #1431, #1433 remain, bedrock-serverless-rag (#1430) next.

**Just done (2026-12-01 to 2026-12-02, driver session, opus):**
- plan-sprint findings mode: #1854, #1858, #1859, #1862 unpacked into #1865 (area/identity, wow-publish follow-ups) and #1866 (area/way-of-working, workflow-gap.sh read error and a conventions.md label); the four sources closed with mapping comments. #1865 and #1866 placed on milestone 29 as steps 35 and 36, both `[depends_on: none]`; `milestone-desc.sh` ran live in auto mode, not denied.
- Milestone 34's description refreshed twice: finished items moved to Done, #1432 marked `[depends_on: none]` at the maintainer's direction, then #1432 moved to Done.
- #1432 (global-bootstrap) cut over in one sitting with the two-session split: the template PR staged flat in `.git/wow-handoff/` (`1432-*`, v1.10, `devcontainer-devapp-tofu` 4.891) and published by the maintainer's `wow-publish` as global-bootstrap#77; host steps 1 to 7 passed (`global-bootstrap-host.log`); follow-ups global-bootstrap#78 to #80 (v0.42.0 pin, `lanes`, `commit_route: api`, `verify / verify` declared, CODEOWNERS `* @Seuss27`, tofu data dir ignored); `-SpecSweep` clean. The maintainer removed JaredGroves-603's direct write access on global-bootstrap and bounty-infra.

**Next:** Driver work: ask the maintainer which comes next. Candidates: stage #1430 (bedrock-serverless-rag) the way #1432 ran, with a brief copied from `.git/wow-handoff/global-bootstrap-host-brief.md`; after the maintainer reacts on #1865 and #1866, one -Spec session per issue; confirm #1432's step 8 on global-bootstrap's first `infra/` PR; #1366 waits on the maintainer decision. Model: opus (architect).

**HITL Gate: OPEN** — the maintainer picks the next item; spec drafting for #1865 and #1866 waits on the maintainer reaction on each issue; every milestone description write, spec and placement waits on the maintainer OK or reaction; #1366 required-checks is the maintainer admin call; every lane PR waits on the maintainer approval; nothing auto-starts a build here.

**Also waiting on the driver or the maintainer:**
- #1430 (bedrock-serverless-rag): it has an old container to retire (#1589's volume check first), every merge there starts a deploy whose `tofu-apply` must be rejected, and it is the first live use of `wow-publish`'s delete path.
- #1432 step 8: the review poller's first gated review waits on global-bootstrap's first `infra/` PR (its only gated path).
- Milestone 33 still lists #1837 as a step.
- Scratch PR #16 and branch `scratch/wow-publish-template-1842` on wb-ruleset-scratch: the maintainer closes and deletes them in the browser. The staged `.git/wow-handoff/1842-*` and `spec-1842.md` copies go once the maintainer is done with them.
- bounty-infra #161/#162 come after #164, with the maintainer's saved draft as reference only.
- The loop image (`scripts/loop/Dockerfile`) is still on `devcontainer-base` 1.6; offered: an issue for a hand bump.
- Carried from sprint 21 (details in `.ai/archive/sprint-21-next-steps.md`): #412's cutover; devcontainers follow-ups; #419's private record and the other out-of-repo follow-ups.

**Critic pass:** none this session (no code diff: triage, milestone descriptions and an out-of-repo cutover). No second-opinion round was attempted.

**Pointers:** [docs/decisions.md](../docs/decisions.md) · sprint plan: [milestone 29](https://github.com/glunk-works/claude-workbench/milestone/29) · [.ai/parked/](parked/)
