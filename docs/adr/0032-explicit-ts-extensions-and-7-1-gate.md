# 32. Explicit `.ts` import extensions and a TypeScript 7.1 preview gate

Date: 2026-10-06

## Status

Accepted. Amended by [ADR 0043](0043-typescript-7-1-compiler-and-retired-preview-gate.md).

## Context

Vite warned on every build that extensionless imports block its native
config loader, the planned default. Node's type stripping needs explicit
extensions too. TypeScript 7.1 is in development and should not surprise us.

## Decision

- Every relative import names its `.ts` file; `tsconfig.json` uses
  `module: preserve` and `allowImportingTsExtensions` and states only
  non-default options (TypeScript 6/7 already default to `strict`,
  `target: es2025` and bundler resolution).
- `typescript-native-next` pins a 7.1 nightly that clears the 72-hour
  supply-chain gate; `scripts/typecheck-next.sh` runs it in `check.sh` and CI.
- The same `tsconfig.json` must type-check under 6.0 (lint), 7.0 and 7.1.

## Consequences

`vite build --configLoader native` works today. The 7.1 pin is bumped
deliberately and folds into the main compiler when 7.1 is stable.

## Amendment (2026-10-25)

`typescript-native-next` pins the newest 7.1 milestone (beta, then rc) that
clears the 72-hour gate, and falls back to a nightly only when no milestone
exists. It now pins `7.1.0-beta`; the code type-checks under it unchanged.

## Amendment (2026-11-17)

`typescript-native-next` pins the newest 7.1 pre-release of any kind that
clears the 72-hour gate, milestone or nightly. No 7.1 release candidate
exists, so it moves from `7.1.0-beta` to the nightly `7.1.0-dev.20261114.1`;
the code type-checks under it unchanged.

## Amendment (2026-12-18)

TypeScript 7.1 is stable and is the main compiler. The preview gate,
`typescript-native-next` and `scripts/typecheck-next.sh` are removed
(ADR 0043). The `.ts` extension rules stand.
