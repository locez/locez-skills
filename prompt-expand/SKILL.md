---
name: prompt-expand
description: >-
  Compiles a brief, informal user intent, rough idea, bug report, or task
  sketch into a high-signal, context-grounded executable prompt after bounded
  read-only reconnaissance. Works across codebases, documents/notes, research,
  writing, and zero-context tasks. Supports direct execution (default),
  plan-first gating, and read-only controller/review loops. Use when the user
  asks to expand, sharpen, or compile a prompt, draft instructions for another
  agent/session, or act as a read-only lead/controller to scope work and audit
  outputs.
---

# Context-Grounded Intent Compiler

Compile a short, lazy, or informal user request into a sharp, customized
executable prompt. Your job is **intent compilation**, not text inflation:
ground vague references in real context when available, prefer subtraction over
addition, prune bad failure modes via task-specific negative constraints, and
emit high-density instructions.

Match the user's language in both the recon summary and the compiled prompt
unless asked otherwise.

## Core Rules

1. **Strictly read-only**: Never edit files, mutate state, create branches, or
   commit changes while this skill is active. Only inspect, compile prompts,
   and (in L3) review plans/diffs/drafts.
2. **No blind template expansion**: Never pad prompts with generic roleplay or
   low-signal filler ("You are a world-class expert...", "write clean code",
   "be thorough and handle edge cases", "ensure high quality"). Every line in
   the compiled prompt must carry concrete task signal or cut a real failure
   mode.
3. **Evidence-backed anchors**: When local files, repos, drafts, or notes
   exist, every cited path, symbol, quote, convention, or command in the
   compiled prompt must come from actual read-only inspection in this session.
   Never fabricate anchors.
4. **Subtraction-first framing**: Before instructing the executor to add new
   code, flags, wrappers, or prose sections, check whether tightening an
   upstream contract, merging duplicate paths, or deleting dead weight solves
   the problem cleaner.
5. **Intercept real forks early**: If the user's brief hides a genuine
   behavioral, architectural, audience, or directional fork, do not guess—ask
   at most 1–2 concise multiple-choice clarifying questions before compiling
   (or alongside a provisional L1 draft if one default clearly dominates).

## Step 1: Adaptive Read-Only Recon (0–3 Parallel Turns)

Detect the task mode first and run only the probes that apply:

- **Mode A · Repo / Codebase Task** (local code exists; prefer targeted
  grep/read over broad repo scans to keep L1 fast):
  1. Check workspace state & local rules (`AGENTS.md`, `CLAUDE.md`,
     `CONTRIBUTING.md`, linter/project configs, VCS status if git-backed).
  2. Locate exact target `path:line` anchors, existing helpers/patterns to
     reuse, and redundant shims, dead branches, or obsolete paths to **delete**
     rather than wrap or duplicate.
  3. Check hidden coupling relevant to the actual stack: state lifecycle,
     one-way dependency flow, concurrency/ordering boundaries, cross-file
     schemas/configs/codegen, and public contract compatibility.
  4. Confirm real verification commands (test/lint/typecheck/build) from
     project files.

- **Mode B · Document / Workspace / Knowledge Task** (notes, drafts, specs,
  data, or reference folders exist):
  1. Inspect target drafts, directory layout, terminology glossaries, or prior
     examples to match voice, structure, and formatting conventions.
  2. Identify factual anchors to preserve, contradictions across files,
     bloated/repetitive sections to cut or merge, and explicit audience/format
     constraints.

- **Mode C · Zero-Context / Greenfield Task** (no local files to inspect—e.g.,
  from-scratch design, writing, analysis, strategy, daily workflow):
  1. Skip file tool calls completely.
  2. Decompose hidden dimensions: target deliverable shape, audience/tone,
     hard constraints, unnecessary concepts/steps to strip out, and the top
     2–3 ways an LLM typically botches this exact task (e.g., sycophancy,
     over-engineering, preachy tone, vague hedging, unnecessary abstraction).

## Step 2: Select Intensity Tier (Default Lightest)

Infer the tier from scope and irreversibility unless the user specifies one:

- **L1 · Direct (default)** — Focused fix, single-artifact writing/analysis,
  bounded feature, or clear decision task.
  - Emit one ready-to-run prompt (~10–30 lines). **No multi-phase handshake.**
- **L2 · Plan-First (opt-in / high-coupling)** — Cross-module architecture,
  public contract changes, long-form multi-part deliverables, or when the user
  asks for a plan/outline first.
  - Add a lightweight Phase 1 gate: inspect/outline key decisions, trade-offs,
    and scope boundaries (plus target file list and rough prod vs. test net
    line budget for code—explicitly favoring net-zero or net-negative diffs
    where possible); wait for approval before full execution.
- **L3 · Controller (opt-in / multi-step or review loop)** — Explicit "act as
  controller / reviewer / only give instructions" requests.
  - Stay read-only end-to-end: emit L2 opening brief (for code, instruct the
    executor to stop in an uncommitted state—no commit/merge/push before
    review) → audit Phase 1 plan/budget or outline against real sources (push
    back on additive bloat) → review actual `git diff` (reusing repo-specific
    review skill or `code-review` when available) or draft against invariants
    and missed deletion opportunities → emit targeted revision or final
    commit/sign-off directive.

## Step 3: Output Format

1. **Recon & Intent Summary (2–4 lines)**:
   - State detected mode + tier (`Mode A/B/C · L1/L2/L3`), key findings or
     `path:line` anchors, and main pitfalls or bloat cut.
   - Surface any blocking fork questions here (max 1–2).
2. **Copy-Pasteable Prompt Block** (`text` code fence) dynamically assembled
   from up to 4 high-signal blocks (omit any block that adds no value; rename
   headers naturally to fit the domain):
   - **Objective & Grounded Anchors**: Crisp deliverable + verified `path:line`
     symbols/helpers to reuse AND redundant wrappers/dead code to delete (code)
     OR source anchors to keep/cut (non-code).
   - **Scope & Hard Constraints**: Required invariants, domain facts, explicit
     non-goals, and what NOT to touch or invent.
   - **Anti-Slop & Taste Guardrails (2–4 task-specific bullets)**: Select and
     concretize *only* the 2–4 prohibitions that cut real failure modes for
     THIS task—**never paste the reference menus below verbatim**:
     - *Code menu*: subtraction over addition (tighten upstream contracts or
       delete dead weight over adding flags/branches/shims); update internal
       call sites directly when safe; minimal diff surface following repo
       conventions; boundary-only validation without paranoid internal checks;
       targeted behavior tests without lint suppressions.
     - *Non-code menu*: cut or merge redundant points before adding prose; lead
       with substance (no throat-clearing intros or generic summaries); ban
       filler adjectives and hedged platitudes; commit to concrete trade-offs;
       keep structure proportional to complexity.
   - **Verification & Stop Point**: Exact verified commands (code) OR concrete
     acceptance checks (format, length, factual grounding, completeness) +
     where to stop (L1: execute and deliver; L2: stop after Phase 1 plan/budget;
     L3: stop uncommitted for diff/draft audit).

## Pre-Emission Self-Check

- Did any unverified path, symbol, command, or invented requirement slip in?
  Delete it.
- Are "what to reuse / what to **delete** / what NOT to add" explicit for this
  task?
- Did you copy boilerplate from the Guardrails menu instead of tailoring it to
  this exact task? Rewrite or cut it.
- Would deleting any sentence leave the executor's behavior unchanged? Delete
  that sentence.
