# Provenance

`domain-modeling/scripts/check-adr-format` is vendored by stacjo at `scripts/vendor/check-adr-format`, with a SHA-256 pin maintained by that consumer.

Not everything here was written here. Without this file, "what changed upstream since I took this?" is an investigation. With it, it is a diff.

**Rule:** a skill copied or adapted from someone else gets a row before it lands. A row with an unknown upstream is fine. A skill with no row is not.

## Adapted from mattpocock/skills

Upstream: <https://github.com/mattpocock/skills>. Last compared: 2026-11-22, against commit `abeeaf9` (after v1.3.1; previous compare `4588b32`).

These started as his and have since diverged, some heavily. Diff against that commit before pulling anything new.

| Skill | Notes on the divergence |
|---|---|
| `codebase-design` | Pruned: dropped duplicated seam rules, the Relationships recap, and generic testability samples. `DEEPENING.md` and `DESIGN-IT-TWICE.md` close to upstream, including fresh-context sub-agents. |
| `diagnosing-bugs` | Plus Phase 0, redaction. Took the pristine-copy diff check for forced reds. |
| `domain-modeling` | Diverged: durable-doc contest, tighter ADR and GLOSSARY rules, ADR examples cut to three. |
| `grilling` | Round format taken from upstream. Silence-adopts-the-recommendation rule is ours. Took "word each question so yes accepts the recommendation" and fresh-context fact finders. |
| `grill-with-docs` | Same composition as upstream. |
| `handoff` | Close to upstream, with his temp-dir resolution order (`$TMPDIR`, `/tmp`, `%TEMP%`). |
| `implement` | Ours drives `judo-review` and `plan-retire`. |
| `plan-retire` | Ours; his repo has no equivalent. Built on his ADR test. |
| `research` | Close to upstream, with his fresh-context rule. |
| `tdd` | Close to upstream, with his catches-and-misses note per seam, plus `tests.md` and `mocking.md`. |
| `wait-what` | Taken 2026-08-21. |
| `pr` | Taken 2026-10-05. Voice moved to `no-ai-slop`. A repo PR template wins over ours. Sections are Why, What changed (one paragraph, plus a Before/After table when cases differ), and Risk, for a cold reader, with word caps in Done. Evidence section dropped. Door and blast radius replaced by Risk bullets: each says what goes wrong, who notices, and what they see, and only adds a consequence the table does not show. A revert bullet appears only when a revert leaves damage behind. The show-me visual menu (pseudocode, call trees, component trees, file trees, Mermaid, diffs) and `CREDITS.md` were removed. That menu came from [Dex Horthy](https://github.com/dexhorthy)'s [`show-me`](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) via Matt Pocock. Worked example kept. |
| `retro` | Taken 2026-10-05. Points at `writing-great-skills` by file (user-invoked), names harness log paths, reads the log in a subagent, sends judgement calls to `CODING_STANDARDS.md` or `judo-review/STANDARDS.md`, and merges steering and no-op checks into one category. |
| `writing-great-skills` | His `writing-for-agents`, renamed and reworked, with our `GLOSSARY.md`. |
| `judo-review` | His `code-review`, renamed, then rewritten: two axes, `STANDARDS.md`, severity and disposition tags. Took fresh-context sub-agents. His foreground-dispatch and tracker-doc wording not taken: ours has no tracker doc. |
| `flow` | His `ask-matt`, renamed and rebuilt around our chains. Took his read-the-SKILL.md-before-asserting line. |
| `exec-plan` | Ours, replacing his `to-spec` and `to-tickets`. Its rules and `TEMPLATE.md` absorb what was kept from OpenAI's ExecPlan spec (`PLANS.md`, removed). |

Selected skills deliberately not taken: `prototype`, `triage`, `teach`, `to-questionnaire`, `loop-me`, `implement-spec` (`implement` covers it), `chief-of-staff`, `wayfinder`, `software-factory`, `wizard`, the `writing-*` trio, and his setup skills. This list is not exhaustive.

## Third-party skills

Vendored whole. Upstream is what I could not verify from the files, so fill it in when you next touch one.

Every `description` below was rewritten to say when to use the skill, not what it does. An upgrade keeps our description.

| Skill | Version declared | Upstream |
|---|---|---|
| `impeccable` | 4.10.0 | <https://github.com/pbakaus/impeccable>, Apache-2.0. The `.agents/skills/impeccable` build at tag `skill-v4.10.0` (commit `b49177d`), taken 2026-11-22. Our files, kept whole on upgrade: `reference/details/` (UI/UX rules from the owner's video notes, checked against web research; `details/sources.md` holds the sources and each deliberate override), `reference/web-interface-guidelines.md`, and the `scripts/local-delta*` tooling. Our edits to upstream files (pointer lines and the SKILL.md description) live in `scripts/local-delta.patch`, and `scripts/local-delta.base` records a hash of every upstream file in the pinned build. To upgrade: check out the new upstream tag and run `impeccable/scripts/local-delta apply <checkout>/.agents/skills/impeccable`. It refuses to start when the tree holds an edit the patch does not capture. It builds the new tree in a staging folder and swaps it in only when the build succeeds. When upstream changed lines next to our edits, it leaves `<<<<<<<` markers: resolve them, then run `local-delta refresh` on the same path. When upstream removed or renamed a file we edit, it stops with nothing changed: undo that edit, run `local-delta refresh` against the old upstream checkout, run `apply` again, re-add the edit in its new home, and refresh against the new checkout. Then diff the old upstream tag against the new one. Where upstream now gives UX advice that contradicts a rule in `reference/details/`, decide which one wins and record it in `details/sources.md`, because `local-delta check` checks files and links, not what the rules say. Then run `./check.sh` and update this row. `./check.sh` runs `local-delta check`, which fails on an edit the patch does not capture, a lost edit, a broken reference link, or a details file missing from `details/README.md`. `web-interface-guidelines.md` fetches <https://github.com/vercel-labs/web-interface-guidelines> `main` at run time, on purpose, to stay current. |
| `nlm-skill` | 0.16.6 | <https://github.com/jacob-bd/gemini-notebook-mcp-cli> (renamed from `notebooklm-cli`; MIT), `src/notebooklm_tools/data/` at commit `7d790ce`, taken 2026-11-22. Our edits: the description, every em-dash in the files replaced with ` - `, and an "Existing notebooks" section that maps each of our notebooks to the work it fits. |
| `sentry-cli` | 0.45.0 | <https://github.com/getsentry/cli>, `packages/cli/plugins/sentry-cli/skills/sentry-cli` at tag `0.45.0` (commit `03f636f`), checked 2026-11-22. Latest release at that date. Only our edit is the description. |
| `graphify` | 0.9.115, see `.graphify_version` | PyPI package `graphifyy` 0.9.115 (<https://github.com/Graphify-Labs/graphify>), taken 2026-11-22. `SKILL.md` is the package's `skill-agents.md`; `references/` is its `skills/agents/references`. Only our edit is the description. |
| `stripe-best-practices` | none | <https://github.com/stripe/ai>, `providers/agent-plugins/plugin/skills/stripe-best-practices` at commit `1bb4869`, taken 2026-11-22. Our edits: the description, and every em-dash replaced with ` - `. |
| `stripe-projects` | none | <https://github.com/stripe/ai>, `providers/agent-plugins/plugin/skills/stripe-projects` at commit `1bb4869`, taken 2026-11-22. Our edits: the description, and every em-dash replaced with ` - `. |
| `security-audit` | none | <https://github.com/cloudflare/security-audit-skill>, MIT (`LICENSE` copied in). `skills/security-audit` at commit `c1c8a8c`, taken 2026-10-24, checked 2026-11-22 (still upstream HEAD). Everything but `SKILL.md` is upstream as-is. Our `SKILL.md` changes, which an upgrade must carry over: user-invoked with a human-facing description; pre-merge PR and uncommitted-change review routed to `judo-review` (a diff between refs stays an audit scope); delegated agents use the default model and are leaves; a delegated-prompt block appended to every prompt (launch no agents, which overrides the agent split in `ATTACK-CLASSES.md`; redact secrets and personal data, covering `observed_result`); a Redact evidence principle pointing at that block; the user accepts the full-audit profile, scope, and agent budget before any agent launches, and again when the wave-1 estimate exceeds it; `no-ai-slop` loaded before Phase 6 prose; requested fixes built as direct changes per the global rules file. |

## Folded into impeccable from emilkowalski/skills

Upstream: <https://github.com/emilkowalski/skills>, MIT, Copyright (c) 2026 Emil Kowalski. Compared 2026-11-22 at commit `64eb3de` (last compared at `2d22863`, 2026-10-23).

Rewritten, not copied whole, into `impeccable/reference/details/`:

| Upstream skill | Lands in | Notes |
|---|---|---|
| `emil-design-eng`, `animate` (+ `RECIPES.md`), `review-animations` (+ `STANDARDS.md`) | `motion.md` | One gate, easing, duration, physical rules, recipes, and review table. Merged with our earlier `details/animations.md`. Exits use ease-out per Emil, not ease-in. The 0.25 icon-swap scale stays as a scoped exception. Stagger is Emil's 30-80ms per item, replacing the old 100ms between content groups. Review keeps the fix order and Block/Approve decision. |
| `animation-performance` | `motion-performance.md` | Merged with our earlier `details/performance.md`. Motion 14.2 shorthand acceleration, the narrow composite tier, and the main-thread list follow the current upstream text. |
| `choreograph` (+ `RECIPES.md`) | `choreography.md` | Rules, cast, relationships, timeline, and interruption rewritten. `RECIPES.md` code is not copied; `motion.md` keeps the CSS stagger. Product stagger totals about 300ms, replacing our 500ms; Persuade heroes keep wider steps. |
| `gestures` | `gestures.md` (Build or reuse, Track then release) | Added to the owner's video-note patterns. Spring and bounce rules merged with ours. |
| `remove-animations` | `motion.md` (Removing motion) | Reduce table, hazards, and cleanup. The tab-indicator recipe stays. |
| `break-ui` (+ `CATALOG.md`) | `worst-case.md`, `worst-case-catalog.md` | Catalog kept close to upstream. Fixture-only `.test` emails, suffix-aware initials, and "no limit found" taken from the 2026-11 update. |
| `mobile-native` | `mobile.md` | Only what `adapt.md` lacks; safe areas and touch targets stay in `adapt.md`. The phone app patterns in the same file come from the UI/UX video notes. Hover wording and status-bar notes updated 2026-11. |

Deliberately not taken: `prototype` (impeccable `generate` covers it), `apple-design`, `find-animation-opportunities`, `improve-animations`, `animation-vocabulary`, `pick-ui-library`, `ask-sonner`, `animate-expo`, `write-swift`, `ask-emil` (a router over Emil's own skills), `learn-taste` (a workflow for writing design rules from corrections, not a UI detail), `ui-cheatsheet.md` and `performance-cheatsheet.md` (covered in `worst-case.md`, `typography.md`, `motion.md`, and `motion-performance.md`; the eased-gradient tip went into `motion.md`).

## Adapted from cursor/plugins pstack

Upstream: <https://github.com/cursor/plugins>, `pstack/skills`, MIT.

| Skill | Notes on the divergence |
|---|---|
| `benchmark-checklist` | Taken 2026-11-23 at commit `7a58391`. Merges pstack's `benchmark-checklist` and `principle-explain-the-number`: the seven questions, the named-limiter rule, the performance mantras from `perf-issue.md`, and a short report. Model-invoked, with a description that says when to use it. Rewritten in our voice, with no links to Cursor's playbooks, and the eval-result line cut to one sentence. |
| `correct` | Taken 2026-11-19 at commit `e5136d8` (dated 2026-10-14), checked 2026-11-22 (no upstream change since). Same idea and same order of levels. Rewritten as numbered steps with Done criteria. Lint split from types into its own rung, so the ladder has five. Each rung points at our skill for it: `codebase-design`, `type-system-discipline`, `tdd`, `domain-modeling`. A fix the user defers goes to `exec-plan`. Corrections found only in session logs go to `retro`. The rule table lives in `CODING_STANDARDS.md` first, not the agent rules file. "Operator" became "user". Model-invoked, with a description that says when to use it. The Agent mistakes branch is ours: it took over the detail of the "Same correction 2x" rule from `AGENTS.md`. |

## Ideas borrowed without the file

Compared Cursor's `pstack` (<https://github.com/cursor/plugins>, `pstack/skills`) on 2026-08-21 at commit `46125561306434d8a1d7745d540d8932ab0cd2a2`.

We borrowed the slop-tell catalogue for `no-ai-slop`.
The Fowler smell baseline and comment rules informed `judo-review/STANDARDS.md`.

On 2026-11-23, at commit `7a58391`, we took ideas from more `pstack` skills, rewritten in our words:

- `blast-radius`: the five-rung evidence ladder, "name the fact it is safe because of", and "look where grep stops" went to `judo-review/SKILL.md` (step 3). The exec-plan risks line says a fact backed only by assertion or a code read gets a prototyping milestone.
- `principle-attack-the-premise`: `diagnosing-bugs/SKILL.md`, a back-edge from Phase 5 to Phase 3. `principle-fix-root-causes`, `poteto-mode/playbooks/bug-fix.md`, and `principle-prove-it-works`: the root-cause rules at the top of Phase 5. `why`: the git log, blame, and PR line in Phase 3.
- `principle-test-behavior-not-implementation`: only the never-happens pairing and the error-type rule, in `tdd/tests.md`. The two-edit test was already in `tdd/SKILL.md`. The external-service line went to `tdd/mocking.md`.
- `poteto-mode/playbooks/refactoring.md`: `codebase-design/REFACTORING.md`, linked from `codebase-design`, `tdd`, and `improve-codebase`. `principle-build-the-lever`: the codemod clause in `exec-plan/SKILL.md`.
- `poteto-mode/playbooks/perf-issue.md`: the performance mantras (seven, with "do it when nobody is waiting"), in `benchmark-checklist`.
- `technical-writing` and `unslop` rules 3, 5, 7, 11, 12, and 33: `no-ai-slop/SKILL.md`. Rule 33 applies to written artifacts, never to caveman replies. Not taken: rule 13 and tab indentation. Diataxis is one sentence.
- `create-verification-skill`, Evidence standards: two sentences in `AGENTS.md` (Verify the outcome).
- `principle-make-operations-idempotent`: one clause in `judo-review/SKILL.md`, orchestration and atomicity pass.
- `principle-migrate-callers-then-delete-legacy-apis`: `AGENTS.md`, Backward compatibility, tied to `exec-plan`'s expand-contract.
