# 43. TypeScript 7.1 is the compiler; the preview gate is retired

Date: 2026-12-18

## Status

Accepted. Amends ADRs [0031](0031-typescript-7-only-compiler.md) and
[0032](0032-explicit-ts-extensions-and-7-1-gate.md).

## Context

TypeScript 7.1.2 is the first stable 7.1 release (`latest` on npm,
2026-12-17). ADR 0032 kept a second type-check on a 7.1 pre-release so 7.1
could not surprise us, and said the pin folds into the main compiler once
7.1 is stable. The code type-checks under 7.1.2 unchanged.

The next line, 7.2, exists only as nightlies. The standing instruction is
"latest stable".

## Decision

- `typescript-native` = `npm:typescript@7.1.2` is the only compiler:
  `yarn typecheck`, `scripts/typecheck.sh` and the editor
  (`js/ts.tsdk.path`).
- `typescript-native-next`, `yarn typecheck:next`,
  `scripts/typecheck-next.sh`, its `check.sh` step and its CI step are
  removed. `check.sh` has eight steps.
- No 7.2 gate is added while 7.2 has no beta. One may be added, as a new
  ADR, when it does.

## Consequences

One compiler, one type-check, one CI step fewer. 7.2 changes surface only
when we bump to it deliberately. `tsconfig.json` must type-check under 6.0
(the lint facade, ADR 0031) and 7.1.
