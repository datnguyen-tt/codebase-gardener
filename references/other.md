# Other stacks

Use the strictest standard tools the repo can absorb, and ratchet with
a baseline. Confirm flags and baseline support against the installed
tool version before writing config.

| Stack | Lint | Types / analysis | Boundaries | Ratchet |
| --- | --- | --- | --- | --- |
| Python | `ruff` | `mypy --strict` or `pyright` strict | `import-linter` | per-file ignores that shrink; a mypy baseline tool |
| Go | `golangci-lint` | compiler, `staticcheck` | `depguard` | `new-from-rev`, so only new code must pass |
| Rust | `cargo clippy -- -D warnings` | compiler | crate and module visibility | `#[allow]` only on listed legacy modules |
| Swift (iOS) | SwiftLint | strict concurrency checking | Swift packages / modules per layer | SwiftLint baseline file |
| Kotlin (Android) | detekt, ktlint | compiler warnings as errors | Gradle modules per layer | detekt baseline file |
| Dart / Flutter | `dart analyze --fatal-infos` with a strict `analysis_options.yaml` | analyzer strict modes | packages per layer | per-file ignores that shrink |
| Elixir | `mix credo --strict` | `mix dialyzer` (needs `dialyxir`) | `boundary` library or `mix xref` | per-file excludes that shrink |
| Shell (bash/zsh) | `shellcheck` (bash/sh only), `shfmt -d` | `bash -n`, `zsh -n` | sourced-file layout | per-file `# shellcheck disable=` list that shrinks |

## Docs to keep when removing comments

Shell usage/help header comments, Python docstrings, Go doc comments on
exported names, rustdoc (`///`), Swift `///` and Kotlin KDoc on public
API, Dart `///`, Elixir `@moduledoc`/`@doc`/`@spec`.

## Slop to look for

`set -x` left on, unquoted variables,
`print`/`println`/`dbg!`/`IO.inspect` left in product code, `sleep`
patching races, `# type: ignore` / `#[allow]` / `@Suppress` /
`// swiftlint:disable` without a reason, force unwraps (`!`, `!!`,
`.unwrap()`) on untrusted input.

## Entrypoint

One `check` command (Makefile, `just`, npm script, Gradle task, mix
alias) that runs lint, analysis, boundaries and tests.
