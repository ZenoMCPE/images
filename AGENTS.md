# Images agent guide

## Pull request descriptions

Use the [PR template](.github/pull_request_template.md) for PRs you open,
including drafts created through the CLI or API. Fill in the required sections.
Update **Review notes** and **Proof** after each round, including what remains
unverified. The automated weekly rules sync keeps its own description and
review exemption.

Follow [Delivery rules](#delivery-rules) to run `codex-review --pr` or
`converge-pr` on the pushed draft. Preserve the generated
**Review** section when editing the body. If the tool is unavailable or
fails to publish, keep the PR in draft and report the blocker. Verify that
`Review record` passes on the current head before marking the PR ready or
merging it.

## Delivery rules

For these rules, a risky change touches a published tag, a patched runtime, or
the client build workflows. Leave out the block's `Built by` line.

The block is a copy from
[agent-workflows](https://github.com/HashimTheArab/agent-workflows). Edit the
rules there, not here: `.github/workflows/agents-block-sync.yml` copies them
weekly and merges its own PR without a review.

<!-- agents-block:start -->
<!-- source: agent-workflows 37c67d7 sha256:58180c1b3be3190b5ef94794db6e4df90b3fa301bb4585f09d420311b150c0c5 -->
- Investigate solo and read-only. Before coding, freeze a **Problem Contract** (at most 5 observable outcomes, explicit `nonGoals`, and owned files) without prescribing implementation or using universal quantifiers (`never`, `any`, `all`) unless marked `grave`. Only the owner changes the contract after Commit 1.
- Subtract before adding. Make the smallest change at the owning layer and delete what it replaces in the same PR. Open the draft PR at Commit 1 so every round is tracked.
- Route deterministically: `<=150` non-test lines on non-risky paths use `codex-review --pr` (one review, plus `--last` to verify a fix, or `--since <clean head>` for post-clean follow-ups); larger or risky changes use `converge-pr` (pass `deep: true` on risky changes; one discovery review, one neutral pre-fix judge, one verified fix batch). Never run multi-round unanimous code panels.
- Hard mechanical stops (pause and hand back to the owner; never auto-rewrite): gross non-test additions grow `>+200` after draft (with net `>250`), total gross non-test additions exceed `800` (with net `>300`) without `owner-accepted`, or a judge flags `redesign`.
- Findings use the fact-grounded schema (`origin`, `faults`, `evidence_rung`, `contradicts_non_goal`, `adds`). Code blocks only `P0/P1` findings that are `introduced`, `newly-reached`, or `breaks-outcome`, need `<=1` fault, reach rung `>=3` (real trace or run), and do not contradict `nonGoals` (`nonGoals` scope out unrequested/pre-existing behavior, never an introduced defect). P2/P3 findings are advisory follow-ups; optional P2 fixes add no new state, timers, flags, or layers.
- Attack the premise: at most 2 review rounds per PR. If a fix causes a new P0/P1, revert the fix instead of stacking patches, and escalate for redesign. Never weaken tests or undo frozen outcomes to satisfy review.
- Cross model families where judgment counts: deep review (`deep: true`, required on risky changes) and the pre-fix judge use a different model family from the primary reviewer; fresh context suffices for fixers and closure. Report any quota fallback in the handoff and stop when no permitted route remains.
- Only review tooling writes `Clean head`; only the owner writes `owner-accepted` or authorizes merges, force-pushes, deploys, and spending. Read advisory bots once on the final head without auto-editing code.
- Before handoff, report **Independent reviewer status** (reviewer, SHA, blocking/dropped counts, judge decisions, CI, and Review record) and end the PR body with `Built by`.
<!-- agents-block:end -->
