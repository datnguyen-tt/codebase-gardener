# Erlang guardrails

Read the repo's `Makefile`, `erlang.mk` or `rebar.config` first. Rule
names and plugin wiring differ between tool versions; confirm each one
against the installed version before writing config.

## Checks to wire

| Check | erlang.mk | rebar3 |
| --- | --- | --- |
| Elvis | use the repo's existing elvis target if there is one (erlang.mk ships an Elvis plugin, `make elvis`); otherwise add elvis (dep or escript) and a target | `rebar3_lint` plugin, `rebar3 lint` |
| xref | `make xref` | `xref_checks` in `rebar.config`, `rebar3 xref` |
| Dialyzer | `DIALYZER_OPTS` | `{dialyzer, [{warnings, [...]}]}` |
| Tests | the repo's CT/EUnit targets from `AGENTS.md`/`CLAUDE.md`, or the Makefile if there is none | `rebar3 ct`, `rebar3 eunit` |

One entrypoint runs all four. erlang.mk may already define `check`:
extend it instead of redefining it. For rebar3, add an alias
(`{alias, [{check, [lint, xref, dialyzer, ct]}]}`).

## Elvis rules

Enforce:

- `no_debug_call` (defaults cover `io:format`, `ct:pal`, …; add `dbg` and
  others via the `debug_functions` option; relax it for `test/`)
- `no_nested_try_catch`
- `god_modules` (pick a limit near the repo's current p90)
- `line_length` (match the repo's existing convention)
- function and module naming, matching the repo's convention

Propose but do not enforce without approval:

- `no_macros`: flags `?MODULE`, logger and record macros everywhere.
  Usually too noisy for an existing OTP codebase.

Baseline: use each rule's `ignore` list for today's offending modules;
remove a module from the list when you touch it.

## Dialyzer

Start with `-Wunmatched_returns -Werror_handling`. `-Wunderspecs` is
noisy; propose it, don't enforce it on the first pass. Dialyzer has no
native baseline: keep a known-warnings file and fail on new lines.

## Erlang-specific slop

- `timer:sleep/1` in product code to paper over ordering; in tests,
  prefer a polling helper the repo already has.
- `catch Expr` and bare `try ... catch _:_ -> ok`.
- Exported functions without `-spec`.
- `io:format` used as logging; use `logger`.
- Commented-out clauses and `%% TODO` without an owner.

Keep: `%%%` headers, `@doc`, `-spec`/`-type`, `NOTE:` invariants, Org
docs under `doc/`, if the repo uses them.
