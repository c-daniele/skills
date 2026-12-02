# Phase 1 - Scoping interview

This phase collects enough approved information to write the project's living
constitution, project direction, daily reading view and working agreement
without inventing policy or premature restrictions.

## Discipline

- **One topic per message.** Ask one topic's related questions, wait, reflect
  the answer in one or two sentences, then continue. Never dump the full bank.
- **Reuse supplied input.** A long opening description may answer several
  topics. Reflect those answers at the relevant topic and ask only for missing
  or ambiguous information.
- **Calibrate depth to delivery mode.** Establish the project stage in topic 2
  (PoC/Prototype, MVP/Iterative, or Production/High-rigor). Keep intensive
  critical exploration on **real usage**, **final objectives**, and
  **solution-space trade-offs** across every mode; keep ceremonial topics
  (Glossary, formal governance KPIs, exhaustive risk matrices, journal, ADRs,
  specs) lightweight or optional in PoC/Prototype mode.
- **Challenge and brainstorm before locking in.** Do not passively transcribe
  first instincts into rigid rules. Actively compare distinct candidate
  approaches, expose blind spots and concrete trade-offs, and test what breaks
  if an early assumption turns out wrong.
- **Never inject unrequested restrictions.** Never preemptively suggest or write
  restrictive limits — such as tight token budgets, banned LLM models or context
  windows, banned external/managed services, or heavy test/approval gates —
  unless the user explicitly asks for them. Whenever a restriction or exclusion
  is proposed, surface its downstream cost first and classify it explicitly as
  either a **hard invariant** or a **revisable guardrail**.
- **Challenge vague language.** Replace words such as “fast” or “simple” with a
  measurable outcome, a concrete example or an explicit decision not to measure
  it.
- **Propose, do not assume.** If the user has not considered a boundary, risk or
  policy, offer two or three plausible choices. Do not select one for them.
- **One deferral is allowed.** After one unanswered candidate round, record an
  open question. If any document depends on a temporary choice, record the same
  choice as `Assumption: ...` beside that dependency.
- **No unsolicited estimates.** Never volunteer effort estimates (person-hours,
  days, story points), execution-time predictions or development-cost
  assumptions unless the user explicitly asks for them.
- **Preserve disagreement.** Record the user's approved intent, not a smoothed
  version of the agent's recommendation.

## Coverage and durable ownership

A topic is complete when every required output has an approved answer, an
explicit stage-appropriate skip (where allowed in PoC mode) or an explicit open
question. The destination column is mandatory: before deleting the brief, every
answer must appear in its owner.

The brief header also records workflow state, the initial path inventory and
the exact selected output list. These are operational facts, not interview
topics; update them at each transition described in `SKILL.md`.

| # | Topic | Must produce | Durable owner |
| --- | --- | --- | --- |
| 1 | Identity | name, slug, one-line description | core documents; slug in masterplan |
| 2 | Problem, motivation and delivery mode | problem, why now, cost of inaction; project stage (PoC/Prototype, MVP, Production) and rigor expectations | Manifesto (problem), Agent Guide (delivery mode) |
| 3 | Users and real-world usage | primary/secondary users, concrete usage walkthroughs, expectation check, tie-break rule | Manifesto |
| 4 | Final objectives, horizons and success signals | ultimate objective (north star), immediate first milestone, observable success & pivot signals, planning assumptions and ordered milestones | Masterplan |
| 5 | Core loop and interfaces | 3-7 actor steps; interfaces and their priority when multiple | Manifesto |
| 6 | Solution space, trade-offs and design principles | 2-3 candidate approaches compared, explicit trade-off choices with revisit triggers, project-specific design principles | Manifesto |
| 7 | Boundaries: hard invariants vs. revisable guardrails | explicit exclusions separated into hard invariants and revisable current-stage guardrails | Manifesto |
| 8 | Constraints, stack and commands | fixed constraints separated from revisable initial defaults; known setup and verification commands | Masterplan, Agent Guide, optional standards |
| 9 | Risks | accepted risks with mitigation, trigger or acceptance rationale (lightweight in PoC mode) | Manifesto |
| 10 | Glossary | ambiguous domain terms and winning meanings (optional in PoC mode) | Masterplan |
| 11 | Working agreement, fast path and estimation policy | task threshold, fast-path / direct-request override, verification rigor, estimation policy (off by default), status meanings for the workplan, language, review/delegation policy, optional journal/ADR/Git/roles/standards | Agent Guide, workplan helper, optional roles/standards |
| 12 | Specifications | profile (default None in PoC mode), ownership, depth policy and any approved initial behavior | optional `docs/specs/`, or hybrid workflow and OpenSpec artifacts |

## Topics

### 1. Identity

This topic is collected during Phase 0 before `backlog init`.

Ask:

- What is the project called, and what repository slug should represent it?
- In one sentence, what is it?

Do not initialize Backlog until all three values are approved.

### 2. Problem, motivation and delivery mode

Ask:

- What problem does this solve, and who experiences it?
- Why is it worth solving now, and what happens if it is not built?
- What existing approach is closest, and why is it insufficient?
- **What project stage / delivery mode fits this kickoff?** Present concrete
  postures so the user chooses deliberately:
  - **PoC / Prototype (Agile / Exploratory):** speed and learning first; minimal
    ceremony; proportional smoke/targeted checks; direct fast-path for
    user-requested punctual changes and immediate deploys; specs, journal, ADRs
    and role docs off by default.
  - **MVP / Iterative:** balanced rigor; core user flows verified; lightweight
    review on architectural or risky changes; fast-path for small punctual
    changes.
  - **Production / High-rigor:** stricter verification, explicit review and
    approval gates, formal specifications or governance as configured.
  - *(Or a custom mix.)*

Reject solutions disguised as problems and problems with no affected actor. Note
that the delivery mode is revisable as the project matures (e.g., PoC -> MVP ->
Production) and immediately calibrates the depth of the remaining topics.

### 3. Users and real-world usage

Investigate how the solution will actually be lived with and operated, not just
abstract personas. Ask:

- Who is the primary user, in what context and at what technical skill level?
  Which secondary users or operators (if any) interact with the result?
- **Concrete usage walkthrough:** walk through 1–2 realistic end-to-end
  scenarios — who triggers the solution, what real inputs go in, what visible
  output or side effect comes out, how often / at what scale it runs, and where
  it lives day-to-day (personal tool, internal team app, external service,
  one-off experiment).
- **Expectation check (“spirit vs. letter”):** what would make you look at the
  delivered result and say *“this nails what I wanted”* versus *“this
  technically satisfies the checklist, but misses the point”*?
- When competing user or operator needs conflict, whose outcome wins and by what
  rule? *(In PoC mode with a single user/operator, keep this to one concise
  sentence.)*

Finish with concrete usage scenarios preserved in `{{USERS_AND_JOBS}}` and an
actionable tie-break sentence in `{{PRIORITY_RULE}}`.

### 4. Final objectives, horizons and success signals

Separate the ultimate destination from the immediate first step so short-term
shortcuts never silently warp the end goal (and long-term ambition does not
bloat a PoC). Ask:

- **Ultimate objective (North Star):** what final outcome do you ultimately want
  this project to achieve if it succeeds?
- **Immediate first horizon (PoC / v1 target):** what is the smallest meaningful
  outcome worth proving first, and what is explicitly deferred to later?
- **Success and pivot signals:** what concrete, observable evidence tells you
  the first horizon is working? What result would cause a pause, rollback or
  change in direction? *(In PoC mode, prefer concrete demo/behavior checks over
  formal 30/90-day governance KPIs unless the user wants them.)*
- **Planning assumptions and major milestones:** what premises does the plan
  rely on (and what evidence supports them), which ordered milestones connect
  the first horizon to the final objective, and which open decisions could
  change scope, constraints or direction?

Limit top-level goals to five outcomes (`{{GOALS}}`). Record observable success
and pivot signals in `{{SUCCESS_CRITERIA}}`, premises in
`{{PLANNING_ASSUMPTIONS}}`, and ordered delivery outcomes in `{{ROADMAP}}`.
Activities such as “build X” belong in Backlog unless they describe a major
delivery outcome.

### 5. Core loop and interfaces

Ask:

- Walk through the repeating behavior from trigger to visible result. Who owns
  each step, and what ends the loop?
- Which interfaces exist or are planned: library, API, CLI, UI, events or
  another surface?
- If there is more than one interface, which is authoritative and in what
  priority order?

The loop should have 3-7 actor-owned steps. Keep the `surfaces` conditional only
when multiple interfaces have an approved hierarchy.

### 6. Solution space, trade-offs and design principles

This is the core critical-thinking round. Do **not** skip straight to abstract
principles or constraints; actively challenge and expand the user's view of the
solution space first.

1. **Explore the solution space:** propose **2–3 genuinely distinct candidate
   approaches** tailored to the problem and usage from topics 2–5 (for example:
   managed/external services vs. custom build, thin direct pipeline vs.
   extensible architecture, richer LLM/context usage vs. deterministic logic,
   human-in-the-loop vs. full automation). State the concrete pros, cons and
   blind spots of each and ask which direction — or hybrid — fits best.
2. **Surface concrete trade-off dilemmas:** present **3–5 project-specific A vs.
   B trade-offs** so the user weighs them deliberately rather than discovering
   them late. Draw from axes that genuinely matter to this project, such as:
   - speed to working slice vs. long-term architectural polish;
   - output quality and capability vs. API/LLM token cost or latency;
   - managed services and stronger models vs. local/minimal-dependency setup;
   - autonomy/automation vs. explicit human control;
   - narrow fit-for-purpose workflow vs. general reusable platform.
3. **Challenge assumptions:** explicitly call out tensions between the user's
   final objective and their preferred trade-offs (*“Choosing A makes B harder
   later — is that intentional, and what signal would make us revisit it?”*).
4. **Distill into durable owners:**
   - Record the explored alternatives, chosen approach, explicit trade-offs and
     revisit triggers in `{{SOLUTION_TRADEOFFS}}`.
   - Derive project-specific **Design principles** (`{{DESIGN_PRINCIPLES}}`)
     where each principle resolves a real trade-off and rules out a plausible
     alternative. Avoid generic slogans.

### 7. Boundaries: hard invariants vs. revisable guardrails

Ask:

- What related capability will the project deliberately not provide, and what
  might a reasonable reader wrongly assume is in scope?
- What is excluded only from the first version (PoC / v1) versus permanently out
  of scope?
- Which platforms, dependencies or operating models are unsupported, and why?

**Mandatory stress-test before recording any boundary:**

- Never preemptively propose restrictive operational caps (such as tight token
  budgets, banned LLM models/context windows, or banned external services).
- For every proposed exclusion or restriction, surface its downstream cost
  (*“Ruling out X means giving up Y — should this be locked permanently or kept
  adjustable?”*) and explicitly separate `{{BOUNDARIES}}` into two buckets:
  1. **Hard invariants:** true deal-breakers (legal, safety, privacy or core
     scope identity).
  2. **Revisable guardrails:** current-stage defaults or v1 deferrals that
     agents should flag and propose amending if they start forcing suboptimal
     solutions.

An empty boundary list is not acceptable for a greenfield project, even in PoC
mode — at minimum, record what the first slice deliberately defers.

### 8. Constraints, stack and commands

Ask:

- Which languages, runtimes, platforms, services and licenses are **fixed
  constraints**, and which are **initial defaults (revisable)** if a stronger
  option emerges?
- What hard budget, compliance, data residency, accessibility, performance or
  team constraints truly apply? *(Never preemptively inject token, model or
  context-window limits or service bans. When the user introduces a limit,
  confirm whether it is a hard cap or an adjustable starting default.)*
- Are exact environment-setup and project-verification commands already known?
- *(Only if coding standards will be written now:)* for every included language,
  what formatter, linter, type check and test commands are approved?

Record `{{CONSTRAINTS}}` with **Fixed constraints** and **Initial defaults
(revisable)** clearly separated. Never invent commands in a greenfield
repository: if no executable setup or verification command exists yet, omit the
corresponding `setup` or `tests` block from `AGENTS.md` and note the missing
decision in its working agreement. The same rule applies to language sections in
coding standards.

### 9. Risks

Adapt depth to the delivery mode from topic 2:

- **PoC / Prototype mode:** keep this lightweight — identify the 2–4 real
  showstoppers (such as unintended data exposure, uncontrolled paid API spend,
  or a critical unvalidated technical premise) with a simple mitigation or
  revisit trigger. Do not manufacture an enterprise risk matrix.
- **MVP / Production mode:** ask about technical, cost, security, privacy,
  operational and maintainership failure. Always cover cost, data exposure and
  bus factor when the project runs services or handles data.

For each accepted risk, record at least one of:

- a mitigation;
- an observable trigger for revisiting it;
- an explicit reason it is accepted without mitigation.

### 10. Glossary

- **PoC / Prototype mode:** optional — ask in one line whether any ambiguous
  domain terms or acronyms should be pinned down now; if none, record
  `No ambiguous domain terms defined yet.` and move on.
- **MVP / Production mode:** ask which domain words, acronyms or component names
  could be read more than one way and which meaning wins. Include only terms
  that could affect a decision or task; do not define everyday words.

### 11. Working agreement, fast path and estimation policy

Translate the delivery mode chosen in topic 2 into concrete, low-friction rules
for `AGENTS.md`:

- **Delivery mode, task threshold and fast path (`{{DELIVERY_MODE}}`,
  `{{WORKING_AGREEMENT}}`):**
  - Confirm the delivery posture (PoC/Prototype, MVP or Production) and how it
    evolves later.
  - Define what work requires a Backlog task versus what runs on the **fast
    path** (mechanical changes, quick fixes, prototype tweaks).
  - Confirm the **direct-request / immediate-change rule:** when the user
    explicitly asks for a punctual fix or immediate deploy, execute it directly
    without imposing unrequested task bureaucracy, full E2E validation or
    end-user approval rituals (raising a brief 1–2 sentence note only when a
    concrete destructive, security or irreversible risk exists).
- **Verification rigor and review policy (`{{REVIEW_POLICY}}`):**
  - Match checks to the delivery stage (e.g., PoC: targeted smoke/sanity check
    proportional to the change; MVP/Production: agreed test and review gates).
  - Confirm what review or approval is genuinely required (in PoC mode, avoid
    mandatory pre-implementation or end-user sign-off gates for routine changes;
    reserve stops for irreversible, destructive or paid external actions, or
    Manifesto invariant conflicts).
- **Estimation policy:**
  - Default **OFF**: explicitly record that agents must **not** add effort
    estimates (person-hours, days, story points), execution-time predictions or
    development-cost assumptions unless the user explicitly requests them. Only
    enable estimation if the user explicitly opts in.
- **Board status meanings (`{{WORKPLAN_SETTINGS}}`):**
  - Inspect `backlog config get statuses`. Propose the status mapping for
    proposed, authorized (`ready`), active, waiting, inactive and completed
    (`done`) per [workplan setup](workplan.md) so the user can confirm quickly
    rather than defining each column from scratch.
- **Language policy:**
  - Confirm which language applies to project records, code comments,
    documentation and product copy. Do not assume product copy is English.
- **Optional practices (adaptive defaults):**
  - **PoC / Prototype mode:** recommend leaving journal, ADRs, coding standards,
    separate role contracts (`docs/agent-roles.md`) and formal Git ceremony off
    by default (single-agent `DELEGATION_POLICY`), and confirm in one concise
    prompt whether the user wants to enable any of them or add a minimal Git
    rule.
  - **MVP / Production mode:** ask separately about journal policy, durable
    ADRs, Git branch/merge/commit policy, bounded delegation and optional
    `docs/agent-roles.md` (following [delegation.md](delegation.md)), and
    optional `docs/coding-standards.md` (collecting real rules rather than
    generic template text).

Record `DELEGATION_POLICY` even when the answer is single-agent; do not infer
authorization from a role name or from selecting an OpenSpec schema. The
rendered `AGENTS.md` must reflect these answers exactly. Omit `journal`,
`decisions` or `git` blocks when the corresponding practice is declined or not
applicable.

The `delegation` conditional selects the portable role-contract document, not a
runtime agent configuration. Its policy belongs in the agent guide. Its
keep/drop decision is independent of the specification profile chosen in topic
12.

### 12. Specifications

- **PoC / Prototype mode:** recommend **None** by default (manifesto +
  masterplan + Backlog only) and ask in one line whether to keep that lean
  setup or opt into plain Markdown or OpenSpec + Backlog.
- **MVP / Production mode:** default to later unless the user already requested
  specification-driven development. Select one profile:

  - **None:** omit all generated spec-profile blocks.
  - **Plain Markdown:** use the index/domain procedure below.
  - **OpenSpec + Backlog:** recommend this when the user wants structured SDD
    with lean task management. Read
    [spec-driven-workflow.md](spec-driven-workflow.md), then confirm source
    ownership, direct/lean/design thresholds and the initial change scope one
    topic per turn. Record `SPEC_SOURCE_MAP` and `SPEC_POLICY` in the brief.
    Keep detailed design choices out of requirements and task status out of
    specs. Do not also create plain specs for the same behavior.

For the plain Markdown profile, ask which option the user approves:

1. create only `docs/specs/README.md`, explicitly stating that no domain specs
   are approved yet; or
2. name each initial domain, approve its filename and content, and render it
   from `assets/templates/SPEC.md.tmpl` in the same write.

The index may link only to domain files created in the same approved operation.
Its existence does not make it authoritative for behavior it does not cover.
For each named domain, preserve a complete draft in the kickoff brief: name,
purpose, filename, status, scope, requirements, behavior, invariants and
cross-references. Do not rely on conversation history to reconstruct it.

For the hybrid profile, offer workflow setup only or complete initial change
drafts. Preserve each change ID, schema selection, proposal, capability delta
and applicable design in the brief. Canonical main specs represent approved
current behavior; unimplemented greenfield behavior stays in a change. A
documents-only checkpoint leaves that change open with no generated tasks.

## Exit criteria

- Every checklist output has an approved answer, stage-appropriate skip or
  explicit open question.
- Every placeholder required by the selected templates has approved content.
- Proposed boundaries and constraints clearly distinguish hard invariants from
  revisable guardrails/defaults, with no unrequested restrictions injected.
- Optional blocks have an explicit keep/drop decision.
- The proposed rendered artifacts preserve every durable brief fact in its
  designated owner and contain no unsolicited effort/time/cost estimates.
- The user approved the complete rendered proposal before files are written.

## Handling deferrals

For every deferred answer:

1. Record the question and owner in the brief. Put direction-changing questions
   in the masterplan; process questions in the guide; item-specific unknowns in
   the relevant Backlog record when it exists. Do not create work for a
   deferral.
2. If a selected document depends on a temporary answer, put
   `Assumption: <choice and reason>` next to the dependency as well.
3. If no temporary answer is needed, do not invent one.
4. List all recorded assumptions when proposing and reporting artifacts.
