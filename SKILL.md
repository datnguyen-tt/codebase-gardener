---
name: codebase-gardener
description: >-
  Harden a repository so AI agents cannot add slop by default: audit
  anti-patterns, then install deterministic guardrails (linter, type or
  spec checker, dependency boundaries, one `check` entrypoint) and
  ratchet the code toward them. Use when onboarding an existing repo for
  agents, cleaning up accumulated slop or tech debt with enforceable
  rules, or setting up lint, typecheck or boundary gates in any
  language (TypeScript, Python, Go, Rust, Swift, Kotlin, Erlang, …). Not for
  routine PR review, a one-off refactor, or a single bug fix. Based on
  the ideas in Lauren Tan's video (https://www.youtube.com/watch?v=O_zcc6Xl12g),
  adapted and refined.
disable-model-invocation: true
---

# Codebase Gardener

Turn a repo into a high-trust environment: agents copy what the code
already does, so remove the bad patterns and make the toolchain reject
new ones. Based on the ideas in Lauren Tan's video
(https://www.youtube.com/watch?v=O_zcc6Xl12g), the AI Engineer talk
"All Code Is Slop (Except Mine)", adapted and refined (see the README
for credit). Independent adaptation, not affiliated with or endorsed by the
author.

## Precedence

1. Repo `AGENTS.md` / `CLAUDE.md`
2. Skills for the detected stack or project, if any are installed (a
   language convention skill, a framework best-practices skill, a
   project review checklist)
3. The user's own working rules, if any are installed
4. This skill

When this skill and a higher source disagree, the higher source wins
and the audit report says so.

## Inverse trust pyramid

Prefer the higher layer; drop to the next only when the higher one
cannot express the rule.

1. **Code and architecture**: API shape, directory boundaries, types.
2. **Static guardrails**: linters, dependency-graph rules, banned APIs.
3. **Runtime verification**: tests and harnesses an agent can run.
4. **Prose**: short `AGENTS.md` / `CLAUDE.md` for judgment calls only.
   Prose never stands in for a rule a tool could enforce.

## Principles

- **The codebase is the prompt.** A workaround left in place gets
  copied. Fix the root cause, then remove the pattern.
- **Comments are a liability, not documentation.** Delete only:
  narrative comments that restate the code, excuse comments
  (`workaround`, `hack`, `temporary`, `TODO` without an owner) after fixing what
  they excuse, and commented-out code. Keep API docs and anything the
  repo or stack skill requires (docstrings, JSDoc/TSDoc, rustdoc,
  `@doc`/`-spec`, file headers); the stack reference lists them. Also
  keep comments that record an external constraint (protocol quirk,
  upstream bug, regulation) and linter directives.
- **Wrap nuance-heavy APIs.** If an API is easy to misuse (raw timers or
  sleeps, raw SQL strings, unchecked casts; in React, effects for
  subscriptions are an example, not a universal ban), put it behind
  a small typed internal module and ban the raw call by lint rule.
- **Directories enforce layers.** Edge/UI code must not reach into
  persistence or core internals; make the dependency checker fail when
  it does.
- **Every correction becomes a rule.** A fix found in the audit gets a
  lint or static check with a prescriptive message: what to use
  instead.
- **Ratchet, don't big-bang.** On an existing repo, record today's
  violations as a baseline and fail only on new ones. Zero new
  suppressions: do not add any in lines you write or change. Pay down
  the baseline only inside the approved scope, in later scoped passes.

## Workflow

### Phase 1: Recon (read-only)

1. Detect stack, build tool, and existing checks. Read the build files
   before assuming a target exists or is missing.
2. **Build the exclusion list.** These files are not the repo's own
   code to garden; list them in the report, then leave them out of the
   audit, the refactor and the lint baseline:
   - **Vendored code**: someone else's copyright or license header,
     `vendor/`, `third_party/`, `deps/`, copied completion scripts or
     libraries. Edits there are lost on the next upstream update; fix
     upstream instead.
   - **Generated code**: lockfiles, build output, files marked
     "generated" or "do not edit".
   - **Templates and tool-owned config**: starter files and examples
     meant to be copied (`template.*`, `examples/`), and config a tool
     writes with commented-out options as its documentation (for
     example a generated or vendor-owned settings file). Commented-out
     options there are reference, not dead code; `sleep` in a template
     is an example, not a race fix.
   - Files that another skill or `AGENTS.md` assigns to a dedicated
     owner.

   When unsure, put the file on the list as "needs confirmation" rather
   than auditing it.
3. Map directories to layers (transport/API, domain, persistence, UI).
4. Run the repo's own build and test commands (from `AGENTS.md`/`CLAUDE.md`, or the build files and CI config if there is none) to get
   a baseline. Record failures; do not fix them yet.

Then read only the reference for the detected stack:
[TypeScript/JS](references/typescript.md),
[Erlang](references/erlang.md), or
[Python, Go, Rust, Swift, Kotlin, Dart, Elixir, shell](references/other.md).
A polyglot repo (web frontend + backend) gets one per stack, each with
its own checks under the single entrypoint.

### Phase 2: Audit (read-only)

Scan the repo's own code (everything not on the exclusion list) for:

- comment slop (as defined above);
- escape hatches: sleeps patching races, suppressed warnings or types,
  missing types or specs on public APIs, leftover debug output;
- oversized modules and deep nesting;
- layer and boundary violations.

Write the **audit report**: the exclusion list with a reason per file,
then for each finding the file, line, category, proposed
deterministic fix (which rule, which wrapper), and whether it goes in
the baseline or is fixed now.

**Stop here.** Show the report and wait for the user to approve the
scope. Phases 1–2 change nothing; everything after does.

### Phase 3: Guardrails

Before changing anything, require a clean working tree and do the work
on a separate branch. Then **list every tool, dependency and config file
you plan to add or change (including `package.json`, `rebar.config`,
lockfiles) and wait for the user to approve that list**. Only then
install or tighten the tools from the stack reference so violations fail
the build, with today's violations baselined. Wire one entrypoint
(`make check`, `rebar3 check`, `npm run check`, …) that runs lint +
dependency check + type/spec check + tests. Extend an existing `check`
target rather than replacing it, and use a form the repo allows (some
repos forbid a Makefile; a script or a pre-commit hook works too). The
exclusion list goes into each tool's ignore config.

Never commit or push unless the user asks. When asked, guardrail
config is its own commit or pull request, separate from the
refactor.

### Phase 4: Weed

Within the approved scope:

1. Remove comment slop; fix the root cause behind each excuse comment.
2. Add missing specs/types on public interfaces.
3. Split oversized modules; move nuance-heavy APIs behind wrappers.
4. Shrink the baseline only for the violations inside the approved
   scope; do not clean the rest of a file just because you touched it.

For the mechanics: when a refactor changes behaviour-bearing code, write
or run a test first (use a test-driven-development skill if one is
installed); before claiming a phase is done, run the checks and quote
their real output (use a verification skill if one is installed).

### Phase 5: Verify and trim prose

1. Run the `check` entrypoint until it exits 0 with no new suppressions.
2. Run the tests or start the service to confirm no regressions.
3. Propose a shorter `AGENTS.md` / `CLAUDE.md` as a diff (layer map,
   the `check` command, judgment calls; drop prose the tools now
   enforce) and apply it only after the user approves. If the repo has
   none, offer to create a short one instead of assuming it exists.

## Output

1. **Guardrails**: tools, config files, each custom rule and its
   message.
2. **Weeded**: comment slop removed, anti-patterns fixed, modules split,
   baseline before → after.
3. **Proof**: the exact `check` command and its passing output.
4. **Deferred**: baseline items left, as a short list for later passes.
