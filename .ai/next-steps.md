# Cursor — claude-workbench

**Now:** **Sprint 24** (cursor id `sprint-24`), status **implementing**, milestone 29 (*Follow-ups: host and script hardening*): no lanes live; open items are #1366 (the maintainer's admin decision), #1797 and #1835. The driver is also running milestone 34's #1429 (bounty-infra onto the dev-container template) with a host session.

**Just done (2026-11-30, driver session, opus):**
- #1753 specced (escalated, redrafted on the maintainer's `choice=amend` answer, which made both refusals about a copy under the tokens root print the bare command), built in a lane, merged as #1834 (`0d5490b`). Lane cleaned up. Review finding filed as #1835, placed as milestone 29 step 31.
- Dependabot catch-up: #1833 (`a0d54b7`) added reviewed betterleaks fingerprints for the rc.8 history findings (the fake JWT fixture, a model id); #1824 (`0c0be69`, images 4.888) and #1831 (`7b912a3`, actions incl. devcontainers v1.9) merged. A re-run reuses its event's base sha, so a base-read fix needs `@dependabot rebase`, not a re-run.
- #1366 analysed: recommend requiring `secrets / scan` and `verify / verify`; invariants check 26 skips `uses:` jobs, so a spec must teach it caller-job names; the live ruleset goes first, then the PR.
- bounty-infra cutover prepared: refreshed `.git/wow-handoff/bounty-infra-host-brief.md` (host half, mailbox protocol, one-way trust), staged `bounty-infra-template/` (devapp-tofu 4.888 by digest, attestation verified) and `bounty-infra-template-pr.md`. Hatch decided: no extras; the move to uv is bounty-infra's first lane after cutover (`bounty-infra-uv-issue.md`).

**Next:** Driver work: run the bounty-infra cutover (#1429) through the `.git/wow-handoff` mailbox. Arm a background watch on `bounty-infra-host.log` (shape-filtered status lines), read `bounty-infra-driver.log` for what was already said, review the template PR when step 3 opens it, and file `bounty-infra-uv-issue.md` on glunk-works/bounty-infra as the dev App once step 5 is done. On milestone 29, #1366 waits on the maintainer's decision; #1797 and #1835 wait for the maintainer to say which is next. Model: opus (architect).

**HITL Gate: OPEN** — every bounty-infra host step (mints, broker.json, reinstall, App installs, first start of day) and its template PR approval are the maintainer decisions; the #1366 required-checks decision is the maintainer admin call; every spec waits on the maintainer reaction and every lane PR on the maintainer approval; nothing auto-starts a build here.

**Also waiting on the driver or the maintainer:**
- bounty-infra: the host session has not started yet; its first prompt is to read the brief and start at step 1. The template PR is host-pushed (the dev App reaches bounty-infra only after step 5); still open in its draft: a Dependabot `docker` entry for `/.devcontainer`. Once #1429 closes, fold the brief + mailbox + staged-template split into DEV-CONTAINER.md / cutover.md as a docs PR, then reuse it for #1430–#1433.
- #1834's printed-home change reaches the host only after a host-tools reinstall (bounty-infra step 4 does one).
- A plugin release is due: #1815's `Expected red:` line and `workflow-gap.sh` reach lanes only once the installed plugin moves past v0.41.0.
- The loop image (`scripts/loop/Dockerfile`, `ARG BASE_IMAGE`) is still on `devcontainer-base` 1.6; Dependabot does not track it by design. Offered: an issue for a hand bump.
- #1624 needs the maintainer's reaction before its spec. #1806 closes when #1366 merges. #1817 is unmilestoned; `/way-of-working:plan-sprint` places it and the reviewer App findings issues.
- devcontainers#735 names #1817's launcher in that repo's `docs/host-steps.md` after it ships.
- #1591: each other glunk-works repo switches at its milestone 34 item.
- Carried from sprint 21 (details in `.ai/archive/sprint-21-next-steps.md`): #412's cutover; devcontainers follow-ups; #419's private record and the other out-of-repo follow-ups.

**Critic pass:** this driver session's one diff (#1833, `.betterleaksignore` only) touches no `code_paths`; no critic pass ran on it. The #1753 lane's PR #1834 carries its own record (architect, security-critic, docs-consistency, 2 rounds, converged).

**Pointers:** [docs/decisions.md](../docs/decisions.md) · sprint plan: [milestone 29](https://github.com/glunk-works/claude-workbench/milestone/29) · [.ai/parked/](parked/)
