---
name: conversation-to-spec
description: Turn a design conversation or interview transcript (e.g. a grill-me/grilling session) into a clean, repository-aware spec ready for planning. Use when the user invokes conversation-to-spec, asks to capture, distill, write up, or spec out the current discussion, or says a grilled design should become a spec. Saves the result under docs/plans/specs/. Do not implement or write an implementation plan.
argument-hint: "Spec topic or existing spec path to update [optional]"
disable-model-invocation: true
compatibility: Works with repository-aware coding agents that can inspect files and create Markdown documents.
metadata:
  version: "1.0.0"
---

# Conversation to Spec

Turn the current conversation — typically a long design discussion or `grill-me`/`grilling` interview — into a clean, complete, repository-aware spec that a downstream planner can turn into an implementation plan without re-asking settled questions. This skill is refinement-only: do not implement the feature, modify application code, install dependencies, run migrations, or write an implementation plan with sequenced steps, file-level changes, branches, or commits. The only intended write is the final spec document under `docs/plans/specs/` (and, if necessary, creating that directory).

The output is the direct input for the downstream pipeline (`check-spec` → `plan-spec` → optionally `spec-to-issue`): it states **what** and **why** plus binding constraints, never **how** step-by-step.

## Inputs

The design to specify, taken from (in order):

1. The topic, spec path, or focus hint passed as an argument (e.g. `conversation-to-spec forum notifications`, or `docs/plans/specs/04-city-inventory.md` to update).
2. The conversation most recently held in this session — questions asked, answers given, decisions made, links, screenshots, and partial notes.

Start from whatever the conversation contains; do not demand a formal draft. A separate draft file is not required — the conversation *is* the source. If the conversation has not yet identified a topic, ask the user to describe the problem, goal, or design to specify. Then continue through this workflow.

## Workflow

### 1. Establish intent and extract from the conversation

1. Restate the intended outcome in one or two sentences and identify the scope you currently understand.
2. Re-read the conversation end to end before doing anything else. Build an extraction ledger:
   - **Explicitly decided:** the user stated it directly (requirement, scope boundary, constraint, rejection of an alternative).
   - **Agent-suggested, user-accepted:** the agent proposed it and the user agreed (even with a bare "yes" / "sounds good") — treat as decided, cite the exchange.
   - **Agent-suggested, unconfirmed:** proposed but never answered — treat as an open gap, never as decided.
   - **Contradicted:** the user changed their mind mid-conversation — later statements win; record the superseded position under `Resolved decisions` so the planner sees the reversal.
   - **Dropped threads:** raised but never resolved and not needed for the stated goal — record as out-of-scope, do not silently absorb them.
3. If the conversation covers two or more separable topics that each deserve their own spec, stop and ask which one to specify first (one spec per run). Never merge unrelated designs into one spec.
4. If an existing spec file was named (argument or conversation), read it in full first and note its stated goal, scope, requirements, constraints, terminology, and open items exactly as written. The conversation amends or replaces it only where the user said so; everything else carries over.

### 2. Inspect the repository

1. Inspect relevant repository instructions, living documentation, and context before refining:
   - `AGENTS.md`, `CLAUDE.md`, `README`, contributor/development guides, and relevant package/build/test configuration.
   - `docs/documentation-guidelines.md` first (living vs. historical rules), then `docs/architecture.md` plus the topic guide(s) and `docs/specs/*.md` entries covering the affected subsystem (list `docs/` and read only what the topic touches; treat `docs/plans/`, `docs/plans/specs/`, `docs/plans/finished/`, and `docs/mvp.md` as historical context, not system truth).
   - Existing specs in `docs/plans/specs/` if they relate to the same feature or subsystem (to avoid duplication or contradiction).
   - Existing architecture, conventions, nearby implementations, data models, routes, UI components, tests, and migrations relevant to the topic.
2. Use read-only exploration while investigating. Do not make application-code changes.
3. Distinguish verified facts from assumptions. Cite concrete repository paths and, where useful, symbols or line ranges. Do not claim to have inspected files you have not read. Do not invent filenames, APIs, schemas, framework capabilities, or existing behavior.
4. Ground every conversation claim that touches the codebase: confirm it, correct it (noting the correction as an assumption for the user to verify), or mark it explicitly as unverified in `Risks and assumptions`. Never let a mistaken recollection from the interview harden into a spec constraint.
5. Check whether `docs/plans/specs/` exists and determine the next `NN-` prefix as described under §6.

### 3. Identify gaps and ask minimal clarification

The user has typically just endured a long interview — do not re-grill them. Before writing the final spec, identify only ambiguities that would force a downstream planner to guess about behavior, scope, integration, data integrity, security, compatibility, or acceptance.

Cover two question families (only where the conversation left them open):

- **Design / product questions:** goal and motivation, target users/actors, in-scope vs. explicitly out-of-scope behavior, functional rules, UX states (happy, empty, loading, error), triggers and preconditions, edge cases and failure paths, non-functional expectations (performance, accessibility, i18n) only where they constrain the design.
- **Architectural / technical questions of higher importance:** where the capability belongs in the existing structure, which subsystems are touched and which are left alone, reuse vs. new abstraction, new-dependency proposals (why needed, alternatives considered, versioning/license/maintenance impact), data ownership and API contracts, persistence and migration needs, auth/tenant boundaries, backwards compatibility, rollout and operational concerns. Do not decide low-level implementation details (exact function names, step order, file-by-file diffs) — those belong to the planner. Resolve only the constraints the planner needs.

Classify each gap:

- **Blocking**: a decision is required before a reliable, plan-ready spec can be produced.
- **Non-blocking**: a reasonable default is safe; document it as an assumption and invite correction.
- **Out of scope**: potentially relevant, but not needed for the requested outcome; do not expand scope without approval.

Rules for this step:

- Ask at most one small, coherent batch. Prefer a short numbered list (3–5 questions max per round). Each question must:
  - Explain the decision briefly when the consequence is not obvious (especially for architectural choices: what breaks or locks in if decided wrong).
  - Be specific and answerable.
  - Offer a recommended default where useful, without steering the user deceptively. For architectural questions, always offer at least the "fit into existing structure" alternative alongside the "new dependency / new subsystem" alternative with trade-offs.
  - Avoid asking for information already present in the conversation, the repository, or earlier answers. Re-asking a settled interview question is a defect — check the ledger first.
- For minor choices, use established project conventions and record the assumption instead of asking.
- If a blocking question remains, stop and wait for the user's answer rather than pretending the spec is plan-ready. You may share a brief provisional outline, clearly marked as provisional, but do not save it as a final spec unless the user asks for that.
- After the user answers, inspect any newly relevant code or documentation and repeat the gap check. Continue until all blocking questions are resolved or the user explicitly asks you to proceed with documented assumptions.
- If the user explicitly asks to skip questions, proceed using conservative assumptions and mark the spec `Provisional — assumptions remain` when material uncertainty remains.

### 4. Draft the refined spec

Build the spec from the conversation ledger plus the verified codebase. Ensure that it is:

- **Faithful**: every requirement traces to something the user said or explicitly accepted. Nothing the agent suggested unconfirmed becomes a requirement. Nothing discussed-and-rejected returns as scope.
- **Clean**: one home per fact, consistent terminology, no `XXX`/`TBD`/`etc.`/`as usual` placeholders, no contradictions between sections, no restated effort masquerading as acceptance.
- **Complete**: a downstream planner can derive scope, constraints, and acceptance without re-asking blocking questions.
- **Repository-aware**: every architectural constraint traces to a concrete path or documented convention; integration points name the owning subsystem.
- **Planner-neutral**: states requirements and constraints, never sequenced implementation steps, branch names, per-step commits, or file-level diffs. If exact details depend on implementation-time exploration, state the constraint and leave the choice to the planner explicitly.
- **Scoped**: separate required behavior from optional improvements; avoid unrelated refactors.

### 5. Review spec completeness

Before saving, check that:

- Every user requirement maps to at least one requirement or acceptance criterion.
- Acceptance criteria are observable and testable, not restatements of effort.
- Included vs. excluded scope is unambiguous — including threads deliberately dropped from the conversation, listed under `Excluded` so they do not resurface as planner assumptions.
- Actors, triggers, and preconditions are defined.
- Happy path, edge cases, and failure paths relevant to the promised behavior are covered.
- Architectural fit is stated: affected subsystems, integration points, reuse vs. new code, dependency decisions with rationale.
- Data, API, auth, compatibility, and operational constraints are stated where relevant (omit sections that genuinely do not apply rather than inventing content).
- Terminology is consistent throughout.
- Assumptions and decisions are distinguishable from verified facts. Agent inferences from the conversation are labeled as assumptions, never as user decisions.
- Open questions are either resolved or explicitly marked as non-blocking. A final spec must not contain unresolved blocking questions unless the user explicitly requested a provisional spec.
- No implementation work has been performed and no implementation plan was written.

If a blocker remains, return to clarification instead of saving a final spec.

### 6. Save the spec

Once the blocking questions are resolved, create `docs/plans/specs/` if needed and save a Markdown file there.

Naming:

- Use a short, descriptive, kebab-case slug with a 2-digit ascending numeric prefix: `docs/plans/specs/<NN>-<spec-slug>.md`, e.g. `docs/plans/specs/04-city-inventory.md`.
- Determine `<NN>` by listing `docs/plans/specs/*.md` (plus numbered directories `docs/plans/specs/*/` if used) and taking the highest leading `NN-` prefix found; next number is max + 1, zero-padded to at least 2 digits (`01`, `02`, … `09`, `10`). If no numbered spec exists yet, start at `01`. Do not share the counter with `docs/plans/*.md` — specs have their own sequence. This numbering is shared with `refine-spec` output; both skills draw from the same sequence.
- If a matching spec already exists, read it first. Update it only if it clearly represents the same topic and the user has asked to revise/continue it (keeping its existing number); otherwise choose a distinct slug with the next free number. Never silently overwrite unrelated work.
- Do not add dates to filenames unless the repository convention requires them.

Use this template, omitting sections that genuinely do not apply (do not invent content for them):

```markdown
# <Spec title>

## Goal
Describe the user-visible or technical outcome and why it is needed. One to three sentences.

## Background
Relevant current behavior and context. Link to concrete repository paths and living docs consulted; label assumptions.

## Scope
### Included
- Explicit deliverables / behaviors in scope.

### Excluded
- Related work intentionally not included. Do not touch this without a new decision.

## Actors
Who triggers the behavior and under which preconditions (roles, permissions, pre-states). Omit if genuinely not applicable.

## Functional requirements
Numbered, testable behaviors (FR-1, FR-2, …). Each states what the system must do, not how to code it.

## Non-functional requirements
Only constraints that bind the planner (performance, accessibility, i18n, scale). Omit if none.

## UX and behavior
Relevant states: happy, empty, loading, error, and edge interactions. Describe observable behavior, not components or code.

## Architecture and integration
- Affected subsystems and ownership boundaries (what owns what).
- Where the capability belongs in the existing structure and why.
- Reuse vs. new abstraction decision with rationale.
- New dependencies (if any): why needed, alternatives considered, impact. If none, state `None`.
- Constraints the planner must respect (patterns, layering, state ownership, cross-system contracts).

## Data, API, and compatibility
Only relevant contracts, schema/state changes, versioning, and backwards-compatibility requirements. State `None` / omit when not applicable. Do not prescribe migrations step-by-step.

## Security and failure handling
Applicable authorization, validation authority, privacy, tenant isolation, error states, and recovery behavior.

## Acceptance criteria
Observable, testable outcomes (checkboxes). Each must be verifiable without knowing the implementation.

## Resolved decisions
Important design and architectural questions and the user's answers when they constrain planning (question → decision → rationale). Note where the conversation reversed an earlier position.

## Open questions
Write `None` if all blocking questions are resolved. Any remaining item must be clearly labeled **non-blocking** with its default assumption. A final spec must not contain unresolved blocking questions unless the user explicitly requested a provisional spec.

## References
Conversation source (topic/date/interview type, e.g. `grill-me` session), linked issues/docs from the discussion, and key repository paths consulted.

## Spec status
Use one of:
- `Ready for planning`
- `Provisional — assumptions remain`
```

A spec is `Ready for planning` only when no blocking questions remain and the requirements plus constraints are sufficiently concrete for a planner to produce tasks. The planner sets nothing here; the implementing agent never edits this file to mark progress.

### 7. Report back

After saving, tell the user:

- The exact path of the spec (including the `NN-` prefix, e.g. `docs/plans/specs/04-city-inventory.md`).
- The goal and the key scope boundaries in a short summary.
- Which conversation decisions were captured (one line each for the main ones) and any earlier positions superseded by later answers.
- Any assumptions (especially agent inferences from the discussion) or non-blocking open questions.
- Whether the spec is ready for planning or provisional.
- The suggested next step: run `check-spec` on `docs/plans/specs/<NN>-<spec-slug>.md`, then hand it to the downstream `plan` skill to produce the implementation plan.

Do not start planning or implementation automatically. Wait for a separate, explicit user instruction.

## Interaction rules

- Be concise in conversation; put the detail in the spec file.
- Ask at most one small batch of questions at a time, not an overwhelming questionnaire — the user likely just finished a long interview.
- Never re-ask anything the conversation already settled. When in doubt, quote or cite the earlier exchange.
- Do not begin planning (no sequenced steps, branch names, or per-step commits) or coding merely because the discussion was detailed.
- Do not claim the spec matches the codebase beyond what was actually inspected; do not claim tests pass — this skill neither implements nor tests.
- If the repository cannot be inspected or the agent lacks write access, explain the limitation and provide the spec in the conversation without claiming it was saved.
- If the user explicitly asks to skip questions, proceed using conservative assumptions and mark the spec `Provisional — assumptions remain` when material uncertainty remains.
- Use the question tool for asking questions.
