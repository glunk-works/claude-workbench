# Cursor — claude-workbench

**Now:** **Sprint 24** (cursor id `sprint-24`), status **implementing**, milestone 29 (*Follow-ups: host and script hardening*): no lanes live; open items are #1366 (the maintainer's admin decision), #1797 and #1835. Milestone 34's first cutover (#1429, bounty-infra) is closed; #1430 is next there.

**Just done (2026-11-30, driver session, opus):**
- #1429 closed: bounty-infra cut over to the shared dev-container template with a host session through the `.git/wow-handoff` mailbox, steps 1 to 8 passed. bounty-infra side: template #209, CODEOWNERS `* @Seuss27` and `verify / verify` required (#212), plugin v0.41.0 + `lanes` (#213), uv lane #215 (closes #164, poller's first gated review), `commit_route: api` (#222); review findings in bounty-infra #210; #211 closed as a duplicate of #164.
- plan-sprint placed #1837 (milestone 33), #1838 (milestone 23), #1839 (milestone 34 step 2); milestone 34's description records #1429 done.
- #1841 shipped as #1843 (`66464b4`): DEV-CONTAINER.md *Adding a repo to this host* and `reference/cutover.md` fold in the cutover lessons (two-session mailbox, the maintainer runs every admin-token tool in Git Bash, step 3 via `wow-publish` once #1842 lands, the after-step-7 pin/lanes/commit_route PR). Reviewer App: pass, four non-blocking findings filed as #1844.
- Filed #1842 (WB-D24: a host Claude session must not hold the admin token; `wow-publish` gains what a template PR needs).

**Next:** Driver work: ask the maintainer which comes next. Candidates: place #1842 (unmilestoned) ahead of #1430 in milestone 34 and spec it after the maintainer reacts; ship #1844 (docs-only, the *Removing* step 3 bind-mount exception first); spec #1839 after its reaction; on milestone 29, #1366 waits on the maintainer's decision and #1797 and #1835 wait for the maintainer to say which is next. Model: opus (architect).

**HITL Gate: OPEN** — the maintainer picks the next item; #1842 placement and every spec wait on the maintainer reaction; #1366 required-checks is the maintainer admin call; every lane PR waits on the maintainer approval; nothing auto-starts a build here.

**Also waiting on the driver or the maintainer:**
- #1430 (bedrock-serverless-rag) runs from the merged DEV-CONTAINER.md procedure; its step 3 waits on #1842. Every merge there starts a deploy whose `tofu-apply` must be rejected.
- `.git/wow-handoff/bounty-infra-lessons.md` holds the interim driver-convention prompts; delete its appendix once #1839 ships. bounty-infra #161/#162 come after #164, with the maintainer's saved draft (`_backups/bounty-infra-scan-vm-userdata-uncommitted`) as reference only.
- #1837, #1838, #1839 need the maintainer's reaction before their specs; #1624 too.
- `/way-of-working:plan-sprint` (findings mode) for #1844, #1817 and the reviewer App findings issues; #1806 closes when #1366 merges.
- A plugin release is due: #1815's `Expected red:` line and `workflow-gap.sh` reach lanes only past v0.41.0.
- The loop image (`scripts/loop/Dockerfile`) is still on `devcontainer-base` 1.6; offered: an issue for a hand bump.
- devcontainers#735 names #1817's launcher after it ships. #1591: each other glunk-works repo switches at its milestone 34 item.
- Carried from sprint 21 (details in `.ai/archive/sprint-21-next-steps.md`): #412's cutover; devcontainers follow-ups; #419's private record and the other out-of-repo follow-ups.

**Critic pass:** #1843 (docs PR): architect, security-critic, docs-consistency; 3 rounds, converged; the second-opinion round was offered and declined. Tightenings not applied are listed in its PR body.

**Pointers:** [docs/decisions.md](../docs/decisions.md) · sprint plan: [milestone 29](https://github.com/glunk-works/claude-workbench/milestone/29) · [.ai/parked/](parked/)
