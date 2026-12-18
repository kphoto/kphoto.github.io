# 45. Exact-version preapprovals for releases inside the 72-hour gate

Date: 2026-12-18

## Status

Accepted. Amends [ADR 0014](0014-yarn-and-dependency-policy.md).

## Context

`npmMinimalAgeGate: 4320` keeps every version younger than 72 hours out of
the install. On 2026-12-18 that excluded TypeScript 7.1.2 (published
2026-12-17) and Playwright 1.66.1 (published the same day), both requested
as the newest stable releases. TypeScript 7.1.2 also pulls 21
`@typescript/typescript-<platform>@7.1.2` binaries, and Playwright pulls
`playwright` and `playwright-core`.

Yarn 4.19 offers `npmPreapprovedPackages`: descriptors or name globs that
skip the gate. A bare name or a name glob would skip it for every future
version.

## Decision

- An exception names one exact version: `typescript@7.1.2`,
  `@typescript/typescript-*@7.1.2`, `@playwright/test@1.66.1`,
  `playwright@1.66.1`, `playwright-core@1.66.1`. The glob covers names
  only; the range is still one version.
- Every other package, and every later version of these, stays behind the
  gate.
- `src/versionSync.test.ts` fails if an entry is not `name@x.y.z` or if no
  devDependency is pinned at that version under a related name, so bumping
  a pin forces the stale entry out.
- Entries are removed in the first routine bump after they turn 72 hours
  old, when they no longer change anything.

## Consequences

A requested release can be taken on the day it ships, visibly and for that
release only; the lockfile still records its checksum. The cost is three
days of exposure for those packages, accepted deliberately and reviewed in
the same commit.
