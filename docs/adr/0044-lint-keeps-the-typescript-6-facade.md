# 44. Lint keeps the TypeScript 6 facade; the experimental tsgo backend is not adopted

Date: 2026-12-18

## Status

Accepted. Confirms [ADR 0031](0031-typescript-7-only-compiler.md).

## Context

ADR 0031 said to drop the `@typescript/typescript6` facade once
typescript-eslint supports TypeScript 7.1's API. typescript-eslint 8.76.0
still declares the peer `typescript >=4.8.4 <6.1.0` and loads it at
startup. It adds an experimental backend, selected with
`projectService.EXPERIMENTAL_backend: 'tsgo'` or
`TYPESCRIPT_ESLINT_EXPERIMENTAL_BACKEND=tsgo`, that takes type information
from a TypeScript 7.1 build aliased as `@typescript/native`.

Evaluated on this repository with 7.1.2:

- every rule passes and type-aware rules (`no-floating-promises`,
  `no-unnecessary-type-assertion`, `require-await`) still fire;
- `typescript` (the 6.0 facade) is still loaded, so the facade cannot go;
- a full `yarn lint` takes about 1.6× as long.

## Decision

Lint keeps the classic API through the facade. The experimental backend is
not enabled and `@typescript/native` is not installed.

## Consequences

Lint stays on the supported path and at its current speed. Revisit when
typescript-eslint drops the `<6.1.0` peer or makes the backend stable; then
supersede ADR 0031 as it describes.
