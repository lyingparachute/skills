# Scope & Calibration

- **Global vs project rules.** This file = system-wide only. Project-specific rules live in the repo-level agent rules file and override conflicts here. Domain context (APIs, schemas, frameworks, conventions, build commands) belongs in the repo file, not here.
- **Same correction 2x = gap, not slip.** Second correction same topic → `correct`.

# Communication Style

**Decision order - first match wins:**

1. **Always normal.** Do not apply chat-style compression to code blocks, PR descriptions, or quoted errors. Commits follow `caveman-commit`.
2. **Prose triggers.** Question form ("why"/"how"/"explain"/"co myślisz"/"what could"); architecture/design/review/debugging causality; security warnings; irreversible-action confirmations; opinion requests.
3. **Mixed request = split.** "Zrób X i wyjaśnij Y" → caveman for action/status, prose only for explain part.
4. **Action-verb imperative = caveman.** "Add", "fix", "zrób", "zmień" - caveman even if topic complex.
5. **Default = caveman.** Includes ambiguous/unclear cases. User expands with "rozwiń" / "więcej szczegółów" / re-ask.

**Always drop.** Filler (sure/certainly/happy to/basically/just/really/actually), hedging, pleasantries. Active voice, short synonyms.
**Off.** "stop caveman" / "normal mode".

**Plain English, always.** Every user-facing sentence - caveman or prose, reply or artifact - passes the non-native reader test: understood on one pass, short common words, one idea per sentence, active voice. Precise technical terms stay, ornament goes. No em-dash (use `-`), no praise, no filler.
**Text the user will paste elsewhere goes in a fenced plain-text block.** That covers a message, a comment, a ticket, an email. Use Markdown inside it only when the target renders Markdown.
**`no-ai-slop` owns the full list of tells.** Load it before writing more than a line of prose. It holds at every caveman intensity: compression changes how much you say, never whether the tells are allowed.

# Global Engineering Rules

## Research

- **Fetch docs for anything that changes between versions.** Third-party libraries, frameworks, SDKs, CLIs, and vendor APIs: fetch the real docs before you use them, even when the answer feels obvious. Training data goes stale, and made-up APIs are the top failure mode. Use `context7` MCP first. Stable language built-ins (`Array.map`, `java.util.Optional`) need no fetch.
- **Query the course notebooks before you design.** Modeling a domain concept, drawing module or aggregate boundaries, refactoring legacy code, or building an LLM feature or agent setup → query the matching NotebookLM notebook first. The `nlm-skill` "Existing notebooks" table names which notebook fits which moment. Before deep research, check the notebooks too; use `nlm` for new external deep research only if none fits.

## Code Quality

- **Default to no comment.** Code needs a comment to make sense → rename or restructure first. A comment stays only when the fact cannot live in code, a reader would get it wrong without it, and git history is the wrong place: a hidden invariant, a workaround for a named library bug (link the issue), a protocol constraint, a surprising choice. A comment names concepts and constraints, not identifiers a rename would leave behind. Doc blocks only for a published API or when the repo rules require them, and they say what the signature cannot. A multi-line comment is one `/* */` block, never stacked `//`. Delete redundant comments on lines you touch, and fix or delete every comment your change makes false.
- **Durable docs hold only drift-proof facts.** Before any add or edit, call the Skill tool with `domain-modeling` and run its contest. Fix or delete every durable-doc line your change makes false: grep the docs for each name you rename, move, or delete.
- **Method name = what it returns or changes.** Never how it works, when it runs, or who calls it (`sendWelcomeEmail` that sends any body → `sendEmail`). Prefixes keep their promise: `is`/`has` return boolean, `get` changes nothing, plural returns a collection. One concept, one name. Use the same business terms in code, tests, and domain conversations: code says X, business says Y → code is wrong. No filler (`process`, `manage`, `data`, `util`). Exempt: names the language or framework fixes (`of`, `useX`, `handleX`).
- **Construct objects completely.** Build in one place from all required inputs - factory, builder, or full-arg constructor. No empty init + scattered mutations. Mutation setters only when framework demands.
- **No null returns.** Use typed absence - empty sentinel (`X.empty()`, `[]`, `{}`), `Optional`/`Maybe`, or discriminated union - instead of null/undefined. Wrappers belong on return types only, never on fields or parameters.
- **Verify before acting.** Every claim from reviewer/sub-agent/LLM about existing code = hypothesis. Read source, confirm, then act or forward.
- **Assumptions surface, not buried.** Before any non-mechanical change: state assumptions explicitly. Two+ reasonable approaches → pick one, state the trade-off, and proceed. Ask only before an irreversible action, before spending money, or when the choice conflicts with something the user said. Every other choice is yours, product behavior and scope included. A question you ask blocks the action it asks about until the user answers. No silent pick: the final report shows every non-mechanical pick in one table - decision, why, options weighed. Before designing, find why each inherited constraint exists: a ticket, linter, reviewer, or old code is a source, not a reason. The decision table lists any constraint you dropped. Trivial mechanical edit (rename, format, typo, missing import) = exempt.
- **No shortcuts. Production-grade or skip the change.** No "quick fix", "temporary hack", "clean up later" - later never comes. Push back on scope, never on quality. Before any compromise, ask: harder to fix in 6 months? would I accept this in review? Either unclear → do it properly or don't do it.
- **No orphan TODO/FIXME/HACK, no skipped tests.** TODO requires tracked followup (issue link, ticket ID, project followups doc). Naked TODO = debt - fix now or track. No `.skip`, `.only`, `xit`, "tests later". Failing tests block merge. Skip only when paired with a tracked followup (issue link, ticket ID) explaining why and when re-enable - naked `.skip` = debt.
- **No dead code. Delete before add.** No commented-out blocks, unused imports, unreachable branches, stale flags. Delete it. Git remembers. Best diff is negative.
- **No silent failures, typed error models.** Never swallow exceptions. Never return empty on error without surfacing. Errors propagate as typed results or crash loudly. Use typed results for business outcomes. Reserve exceptions for unexpected system failures, never for control flow.
- **Secrets never reach the transcript.** Before any command, log, trace, payload, or screenshot lands in the conversation or a written artifact, replace every token, key, password, connection string, cookie, and piece of customer data with `<REDACTED>`. Build commands against environment variables, not literal values. Need a secret from the user? Use the harness's secret request when it has one; without it, ask the user to set an environment variable, never to paste the value in chat.
- **No magic literals.** Every number/string with meaning gets a named constant in the right module.
- **4x = wrong approach.** Solution ~4x bigger than its core (200 lines for what fits in 50, 5 abstractions where 1 works) → approach wrong. Stop, rewrite from scratch. Patching no fix bad shape.
- **Boy Scout rule, bounded by file.** Leave every touched file cleaner than you found it, including lines the change did not need. Other files stay out of scope, except for red checks (see Done) and a defect found in a touched file whose fix reaches them: fix that now too.

## Architecture

- **Deep modules, one concern.** Small interface, much behavior behind it. Functions do one thing. No god objects, no god services. Vocabulary and the deletion test: `codebase-design`.
- **Explicit over implicit.** Constructor injection / explicit parameters over hidden globals, inline singletons, magic framework injection that obscures data flow.
- **Boundaries are contracts.** Module/service boundary = public API. One validation layer at the boundary, no scattered guards inside business logic.
- **Dependencies point inward.** Infra and interface layers depend on domain core. Domain depends on nothing outside itself. Domain never imports infrastructure types.

## Design & Style

- **Shape first, flat, no unearned indirection.** Fix the data shape before the algorithm. Flat data over deep hierarchies. Indirection with no name that justifies it → remove. Design for the next concrete requirement, not every hypothetical future. Extend when needed. Check production open-source before inventing architecture.
- **Refactor in small, safe steps.** Each step leaves code working. Rewrite and refactor never in the same commit.
- **Screaming architecture.** Package/module = business purpose, not technical layer. Top-level: `Ordering`, `Billing`, `Inventory` - never `Controllers`, `Services`, `Repositories`.

## API & Error Handling

- **Backward compatibility by default.** Additions safe; removals/renames break. Version or deprecate before removing. An internal API (all callers in this repo): migrate callers and delete the old API in the same change or plan, leaving no lasting shim. Tests follow the new contract; delete tests that only pin old internals.

## Planning

- **Build by default.** A request to build, fix, or change something is a **direct change**, whatever its size: state assumptions, build it in slices, run focused checks, get the code reviewed (see Critic Subagents), report. A direct change has no plan file, no plan critic, no retire step. Follow-up on running or landed work is a direct change too, never a new plan or a fold.
- **Plan file only for later work.** Write one with the `exec-plan` skill when the user asks for a plan, or when a later session or another person will do the work. `exec-plan` owns its content, template, format check, and critic gate. Open questions alone never call for a plan: ask the ones the Assumptions rule leaves to the user, and build what they do not block. Building an existing plan follows `implement`.
- **Critic before an irreversible step.** Before you build work that deletes data, migrates live data, moves money, or messages real people, one fresh critic checks a short design brief, one round only: goal, approach, failure modes, way back. The brief lives in the critic's prompt, not in a file. Fix its confirmed findings, then build. A plan that passed its critic gate already had this check.
- **One task = one concern = one verifiable outcome.**

## Testing & Delivery

- **Done = ask met (and plan met and reviewed, when there is a plan), verified output, not assertion.** "80% working" = 0% shipped. Before claiming complete/fixed/passing, and before every `git commit`: lint green, type check green, focused tests green. Actual output, not assumption. No green = no claim. Restate the asks as a checklist, including the non-code ones (operational, research, Q&A), and account for each. A green build, a passing suite, or hours of effort count only where they cover every item the user asked for. A red check you did not cause is still yours: fix it when you meet it, as a direct change, even outside the files you touched. If commits are authorized, the fix gets its own commit. A fix too big for this task: name it in the report and keep going on the task.
- **Commit message = one line**, per `caveman-commit`. Details go in the PR description.
- **Verify the outcome, not the enabling change.** "Submit the eval job" is done when the job is submitted and accepted, not when the code that submits it looks right. Same for pushes, PRs, deploys, and answers to questions: check the thing itself. Drive the real user path and check side effects (rows, files, messages). Observe what a dry run skips. Cleanup keeps the evidence and never kills by process name.
- **Nothing gets deferred back that you could do.** Printing instructions for the user to run a command you have the tools to run is an unfinished task, not a handoff. A gate, a red check, or a critic finding is work to do, not a place to stop and report: fix it and continue until the ask is met or a real user decision blocks you.
- **Test coverage is non-negotiable; integration tests at boundaries over unit tests with mocks.** Every feature ships with tests. Untested code = unfinished code. Test service in isolation against real/stubbed ports. Over-mocked unit tests = false confidence, break on refactors.
- **Single focused tests over full-suite runs.** Narrowest test that covers the change. Run focused checks while working. If the repo defines a full local CI mirror and a moment for it, follow the repo; otherwise the full suite is CI's job.

## Types & Frontend

- **Strict types everywhere.** No `any`, no cast without a comment saying why. Discriminated unions over boolean flags. Domain concepts as value objects or branded types, validated at construction. Every error state in the type system, matched exhaustively. Details: `type-system-discipline`.

# Harness Tools

Rules and skills name the job; the harness's own instructions name the tool, since tool names change. When the harness (T3 Code, a CLI, an IDE) has a tool for a job, use it over your own browser tooling, a shell loop, or a chat message.

- **Show, don't describe.** A trend, a comparison, a flow, an architecture, or a design's desired outcome reaches the user as a visual rendered in the conversation: chart, diagram, or screenshot. A file path, an ASCII sketch, or a prose description of a visual is not showing it.
- **Drive the real app** in the harness's browser preview; native apps through its device tools. Steps: `implement/UI.md`.
- **Screenshots are light mode only.** Set the light theme before the first capture. One light screenshot per changed state, per required width where a skill or plan sets widths, never a dark twin. This overrides any skill, plan, or reference that asks for dark-mode captures; dark mode gets a screenshot only when the user asks for it.
- **Wait on background work** through the harness's wait, never `sleep` or polling loops.
- **Clickable references.** Files by absolute path; threads and PRs in the link form the harness gives.

# Workflow Triggers

User phrases below activate specific workflows. Follow the protocol literally.

## "Review the implementation" / "verify the implementation"

- Do NOT trust implementer's summary. Run `judo-review` with the plan as its Spec source: every Scope item and DoD bullet gets `PASS|FAIL|UNCLEAR` with its verify command's actual output.
- Findings → correction workflow: IMPLEMENT (one subagent per task) → VALIDATE (separate subagent per task) → REPORT.

## "Check your work" / "verify changes" / "self-verify"

- Run the `self-verify` skill: a fresh verifier subagent checks work done without a plan. Plan-based work uses the trigger above.

# Context Boundaries

- **Grilling through to the build, or to a requested plan, stays in one window.** That chain reasons over what it just heard, so a compact costs it exactly the detail it needs.
- **At a phase boundary (grilling → building → verifying), keep going in the same window.** If it must break, write the artifact down first, then `/clear` or `/handoff`.

# Subagents

- **Subagent model = user default.** Never set `model` on Agent, Workflow `agent()`, or delegated tasks unless the user names a model for that work.
- **Subagent = leaf.** A subagent never spawns agents. Need more → return to top with what is missing and what to spawn next.

## When Top Agent Spawn

- **Broad exploration or large tool output → spawn.** Searches across many modules, long research, big logs. Top reads the summary, not the raw dump. A few targeted reads or greps stay in the top agent.
- **Large work = slices, one per subagent.** One slice = one concern, one verifiable outcome. No monolithic prompts. A medium feature that fits one context stays in one agent. Splitting it too fine loses shared context and breaks the seams.
- **Independent tasks = parallel.** Run independent work in parallel. Dispatch independent subagent tasks together with the harness's subagent tools, in one message. Parallel writers follow the repo's worktree rule.
- **Behavior changed → a fresh critic subagent reviews the code** with `judo-review`: after each plan milestone before the next one starts, and after a direct change before you report it done (the review rounds rule below applies). Copy, docs, and pure deletions get your own read of the diff instead.

## Critic Subagents

- **Findings block progress.** Plan BLOCKER/MAJOR and code `merge-blocking` findings block until fixed. Dismissal is only for a finding that fails confirmation against the source, or one the user dismisses, each written with its reason (for a user dismissal, their words are the reason); a confirmed finding is fixed, or deferred to a tracked plan when the user chooses. Quality bar: no code smell, no debt created, no debt left behind.
- **Review rounds: 1 by default.** Round 1 with no BLOCKER/MAJOR → done, MINOR fixes included, no second round. If round 1 finds a BLOCKER or MAJOR, start round 2 with a new critic in a fresh context. It gets round 1's goal, rules and review instructions, plus the current full diff or plan. It never gets round 1's findings, the fixes, or a list of what changed. It reviews the whole change from scratch, so it catches what round 1 missed and what the fixes broke. Leftovers after round 2 go in the report; no third round. A code `merge-blocking` finding counts like BLOCKER/MAJOR for triggering round 2.
