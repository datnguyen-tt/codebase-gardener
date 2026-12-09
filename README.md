# Codebase Gardener

A skill for AI coding agents that hardens a repository so agents cannot add slop by default. Written for [Claude Code](https://claude.com/claude-code); portable to other agents that read `SKILL.md`.

It audits anti-patterns, installs deterministic guardrails (linter, type or spec check, dependency boundaries, one `check` entrypoint), and ratchets the code toward them. Use it to onboard an existing repo for agents or to pay down debt with enforceable rules. It is not for routine PR review, a one-off refactor or a single bug fix.

## Table of contents

- [How it works](#how-it-works)
- [Supported stacks](#supported-stacks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Update](#update)
- [Uninstall](#uninstall)
- [Repository layout](#repository-layout)
- [Status and limits](#status-and-limits)
- [Credits](#credits)
- [License](#license)

## How it works

1. **Recon** (read-only): detect the stack and existing checks, build an exclusion list (vendored, generated, template and tool-owned files), run the repo's own build and tests for a baseline.
2. **Audit** (read-only): write a report of findings with a proposed deterministic fix each. **Stops and waits for your approval of the scope.**
3. **Guardrails**: requires a clean working tree and a separate branch, lists the tools, dependencies and config files it wants to change and waits for approval, then wires one `check` entrypoint with today's violations baselined.
4. **Weed**: removes comment slop and fixes the causes behind excuse comments, adds missing types, splits oversized modules, only inside the approved scope.
5. **Verify**: runs `check` and the tests, then proposes (as a diff, not silently) a shorter `AGENTS.md` / `CLAUDE.md`.

Nothing changes until you approve the audit report and the guardrail list.

## Supported stacks

Stack notes live in [`references/`](references/):

| Reference | Stacks |
| --- | --- |
| [`typescript.md`](references/typescript.md) | TypeScript, JavaScript |
| [`erlang.md`](references/erlang.md) | Erlang/OTP (erlang.mk, rebar3) |
| [`other.md`](references/other.md) | Python, Go, Rust, Swift, Kotlin, Dart, Elixir, shell |

A polyglot repo gets one reference per stack, with all checks under a single `check` entrypoint.

## Requirements

- [Claude Code](https://claude.com/claude-code) (CLI, desktop app or IDE extension), or another agent that loads skills from a `SKILL.md` file.
- `git`, to install by cloning.
- The target repo should be a git repository: the skill requires a clean working tree and works on a separate branch.

## Installation

### Option 1: Personal skill (all projects, recommended)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/datnguyen-tt/codebase-gardener.git ~/.claude/skills/codebase-gardener
```

### Option 2: Single project

Run from the root of the repository you want to garden:

```bash
mkdir -p .claude/skills
git clone https://github.com/datnguyen-tt/codebase-gardener.git .claude/skills/codebase-gardener
```

Commit the folder if you want teammates to get the skill too. Remove the nested `.git` directory first if you want it tracked as plain files rather than a nested repository.

### Option 3: Manual download

Download the repository as a ZIP from GitHub, then copy `SKILL.md` and the `references/` folder into `~/.claude/skills/codebase-gardener/` (or `.claude/skills/codebase-gardener/` for one project).

### Other agents

Place the folder wherever your agent loads skills from, keeping `SKILL.md` and `references/` together. The relative links inside `SKILL.md` expect that layout. Check your agent's documentation for the skills directory.

### Verify the install

```bash
ls ~/.claude/skills/codebase-gardener/SKILL.md
```

Then start a new Claude Code session. `/codebase-gardener` should appear when you type `/`.

## Usage

The skill sets `disable-model-invocation: true`, so the agent never starts it on its own, because it edits many files. Invoke it explicitly from the repository you want to harden:

```text
/codebase-gardener
```

You can add a scope in plain words:

```text
/codebase-gardener audit only the src/api directory
```

What to expect:

1. A read-only audit report. Review it and approve, narrow or reject the scope.
2. A list of tools, dependencies and config files it plans to add or change. Approve it before anything is installed.
3. Guardrail config on a separate branch, kept apart from the refactor.
4. The weeding pass inside the approved scope, then proof: the exact `check` command and its passing output.

The skill does not commit or push unless you ask.

## Update

```bash
git -C ~/.claude/skills/codebase-gardener pull --ff-only
```

For a project install, use `.claude/skills/codebase-gardener` as the path.

## Uninstall

```bash
rm -r ~/.claude/skills/codebase-gardener
```

## Repository layout

```text
codebase-gardener/
├── SKILL.md              # the skill: workflow, principles, output format
├── references/
│   ├── typescript.md     # TypeScript / JavaScript guardrails
│   ├── erlang.md         # Erlang/OTP guardrails
│   └── other.md          # Python, Go, Rust, Swift, Kotlin, Dart, Elixir, shell
├── README.md
└── LICENSE
```

## Status and limits

- Not yet evaluated on a benchmark. It has been used by its author on a small number of repositories; the TypeScript and Erlang notes are the best tested, the others are thinner.
- Expect to review the audit report and the guardrail list before anything changes. Running it unattended is not the intended use.
- Some examples (for instance banning a raw API behind a typed wrapper) are illustrations, not universal rules. Follow the target repository's own conventions first; its `AGENTS.md` / `CLAUDE.md` take precedence over this skill.
- Tool flags and rule names change between versions. The references tell the agent to confirm them against the installed version before writing config.

## Credits

The core idea, that agents copy what the codebase already does, so fix the code and make tools reject new slop, comes from Lauren Tan ([@poteto](https://x.com/poteto)), including her AI Engineer talk "All Code Is Slop (Except Mine)" ([video](https://www.youtube.com/watch?v=O_zcc6Xl12g)). This skill follows those ideas and refines some of them, with its own wording and workflow. It is an independent adaptation. It is not affiliated with or endorsed by Lauren Tan or any company.

## License

[MIT](LICENSE) © 2026 Dat Nguyen
