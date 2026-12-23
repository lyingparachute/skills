---
name: implement
description: "Use when the user asks to implement, execute, or build an execution plan, or a report or list of work, in this session."
---

The input is a plan file, or any other description of the work: a report, a list, the user's words.

**No plan file:** build it as a direct change per the global rules file, and write no plan. Take the scope from the user's words, and cut it into slices. Below, read "milestone" as "slice". Skip the lines about `Status`, Progress, the Decision Log, DoD and retiring, and the critic after each milestone. When behavior changed, one fresh critic reviews the full diff after the last slice, or each PR's diff when the work ships as several PRs; the global review-rounds rule decides on a second round. A review count the user names wins over this one.

**A plan file:** build a `draft`, `ready`, or `blocked` plan alike. For a `blocked` one, check the recorded blocker first; when it is gone, clear it from `Status`. Check its facts against the current repo first: every cited `file:line`, every premise, every field or option of an external API. A wrong fact gets corrected in the plan. A gap gets your decision, recorded in the Decision Log. An open critic finding gets settled against the code: fixed, or dismissed with its reason. Then start. A draft gets no plan critic round here; only its irreversible steps get the design check the global rules file asks for, unless the plan already passed its critic gate.

Follow the plan's Scope, Non-goals, and Definition of Done literally, with no drift. Every DoD bullet is a binary check the implementation must satisfy before you call it done.

Keep the plan current as you go: it is the cross-session source of truth, so tick its Progress boxes as work lands. `Status` stays as it was while work runs, becomes `landed` in the commit that finishes the last milestone, and becomes `blocked - <reason>` when the run stops short. A milestone that needs another plan that has not landed is blocked; every other milestone still runs, in plan order. When nothing blocks that other plan, implement it first and say so. A plan in a feature folder: its index row's "starts after" names those other plans, and its row follows its `Status` (see /exec-plan); when the plan and the index disagree on what waits, the plan wins: correct the index and say so in the report. A plan's "do NOT remove X" premise can be invalidated by a later-landed change, so verify such premises against committed code before enforcing them.

Work you find on the way that the ask needs, a red check, or a defect in a file you touch gets built now, as its own slice, never as a new plan or a fold. Name anything else in the report. Work that an open plan already owns stays with that plan. A fact you find that makes another plan wrong (a renamed field, a moved file, a check that now waits) gets corrected in that plan's file now, in the commit of the slice that found it. Done when the other plan reads correct on its own, with no note left in your report for anyone to carry over.

Before milestone 1, run the repo's lint, type check, and the tests of the area the plan touches. Fix a red check you did not cause now, before milestone 1, as a direct change per the global rules file's red-check rule. If commits are authorized, the fix gets its own commit.

Call the Skill tool with `tdd` and use it where possible.

Run typechecking and single test files regularly. When the full suite runs is set by the global rules file's focused-tests rule.

Hand independent slices to parallel subagents, all dispatched in one message; you keep the seams between them. When the repo requires it, each parallel writer works in its own worktree; read-only helpers share the checkout.

A milestone that changes UI follows [UI.md](UI.md); read it before the first UI edit.

After each milestone, dispatch a fresh critic subagent that loads `judo-review` to review it; you never review your own code: it hunts the code-judo moves that leave the codebase more enterprise-level than before. Handle its findings by calling the Skill tool with `receiving-code-review`: every confirmed finding is fixed now. Accept no weak code.

Commit as you go, to the current branch: one commit per verified slice, as soon as its focused lint, type check and tests are green, holding that slice's code, tests and docs. Review fixes land as their own commits after the critic's round. Never squash or amend a milestone into one commit unless the user asks. Worktrees only for parallel writers when the repo requires them, or when the user asks. Write each message with `caveman-commit` and stage only the files the slice changed. The commit that finishes the last milestone also ticks the plan's DoD boxes.

After the last milestone, a fresh critic subagent runs `judo-review` on the whole branch diff, from the parent of milestone 1's commit; its fixes land as their own commits. When it returns `APPROVE`, call the Skill tool with `plan-retire` to close out the plan - extract durable decisions, delete the rest. Merge is not required.

Run until the plan is landed or blocked. When blocked, name each open milestone and its blocker.

Report: what changed, every DoD command with its actual output, the final screenshots of every changed UI state, shown as [UI.md](UI.md) says, deviations from the plan, and the path of each other plan you edited with one line on what changed.
