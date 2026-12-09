# TypeScript / JavaScript guardrails

## Type checker

`tsconfig.json`: `"strict": true`, `"noUncheckedIndexedAccess": true`.
Add `"noImplicitOverride"` and `"exactOptionalPropertyTypes"` only if
the repo can absorb them.

## Linter (ESLint, Biome or Oxlint, whichever the repo uses)

Confirm rule names and options against the installed version; the names
below are ESLint's, so use the equivalent rule in Biome or Oxlint.

- `no-restricted-imports` / `no-restricted-syntax` banning raw
  nuance-heavy APIs, each with a message naming the wrapper to use.
  Example message: "Use `useSubscription` from `lib/hooks`, not raw
  `useEffect` for subscriptions."
- Ban `@ts-ignore` (allow `@ts-expect-error` with a description),
  explicit `any`, `console.*` outside an approved logger.

## Boundaries

Use `dependency-cruiser` or `eslint-plugin-boundaries` to forbid
UI/edge layers importing persistence or core internals.

## Docs to keep when removing comments

JSDoc/TSDoc on exported API, license headers, linter and bundler
directives.

## Baseline

Prefer the linter's bulk-suppression or baseline feature if the
installed version has one; otherwise a tool such as `betterer`, or
per-directory overrides that shrink over time.

## Entrypoint

`"check": "<lint> && <typecheck> && <boundaries> && <test>"` in
`package.json`.
