so even now we are not fully ready to be on typescript 7? why? feels like a shame? only because of eslint dragging its feet? if yes at this point I must ask. do we even need eslint? 

**Inspecting current ecosystem readiness**

I am now closely reviewing the repository dump alongside the December 2026 ecosystem status to pinpoint why we still lack full readiness, carefully analyzing the user's unfinished question to understand their core concern.

**Analyzing typescript version strategy**

I am evaluating our complex TypeScript setup, noting how TypeScript 7 acts as our native compiler while TypeScript 6 remains strictly as an ESLint facade. I'm questioning whether maintaining ESLint is still justified given this tooling overhead and our architectural constraints.

**Verifying strict lint rules**

I am checking our custom AST rules, specifically `kphoto/no-comments`, alongside strict type-checked configurations and exact-version preapprovals for TypeScript 7 and Playwright, noting the performance trade-offs of running type-aware linters against our codebase.

**Cross-referencing type checking rules**

I am now verifying the overlap between ESLint's strict and stylistic type-checked configurations and native TypeScript 7.1 compiler diagnostics, ensuring that my upcoming code analysis strategy properly accounts for oxlint integrations without missing subtle type discrepancies.

**Benchmark script performance metrics**

I am analyzing the timing disparities from our check scripts, noting that Prettier now surprisingly outlasts ESLint while total execution clocks in at seventy-four seconds, driven heavily by expanded end-to-end suites and massive export phases.

**Isolating dual-TypeScript architecture friction**

I am dissecting our split-brain setup, realizing that our editor diagnostics already run on native TypeScript 7.1 while only `typescript-eslint` remains tethered to the older version because TypeScript 7.0 initially omitted the programmatic compiler API before finally introducing the modular IPC-based interface in 7.1.

**Evaluating necessity of ESLint**

I am weighing whether we actually need ESLint here, noting that while `tsc` handles basic checks, type-aware rules like catching floating promises and misused async callbacks provide unique value that native compilation misses entirely.

**Auditing custom lint rules**

I am scrutinizing our specific policy rules in `eslint.config.ts`, realizing that custom constraints like `kphoto/no-comments` and console restrictions could easily migrate to our test suite or a minimal plugin, especially since TypeScript's `verbatimModuleSyntax` already handles type import semantics natively.

**Weighing migration paths forward**

I am assessing our three viable paths, noting that keeping the lightweight TS 6 facade offers zero friction while waiting for upstream fixes, whereas adopting Oxlint paired with the newly stable `tsrs` 7.1 Rust port completely eliminates older dependencies while preserving crucial type-aware rules.

**Reviewing zero-linter trade-offs**

I am weighing the ultimate simplicity of dropping linters entirely against the silent risk of losing critical safety guards like unhandled promise rejection catches and console bans.

**Pruning obsolete dependency gates**

I am noting that ADR 0045 preapprovals can finally be removed from `.yarnrc.yml` since `typescript@7.1.2` and `@playwright/test@1.66.1` have safely cleared the 72-hour `npmMinimalAgeGate` threshold following their recent December publications.

**Verify dependency and timing data**

I am double-checking package versions and benchmark logs against search results, confirming typescript-native is 7.1.2, TypeScript 6 is aliased, and verifying exact phase durations from our 74-second script execution.

Short answer: **you *are* already on TypeScript 7.1 — only `typescript-eslint` isn’t**, and **to be fair to the ESLint/typescript-eslint folks, this one is mostly a calendar problem, not dragging their feet.**

### 1. Why TypeScript 6 is still in `package.json`

Your compiler, editor diagnostics, and CI typecheck gate are all on `typescript@7.1.2` (`typescript-native`). The `@typescript/typescript6@6.0.2` facade exists for one package only: `typescript-eslint` (ADR 0031, ADR 0044).

The reason it’s still stuck is architectural and timing-based:
- **TypeScript 7.0 (July 2026)** shipped the Go compiler **without any programmatic API**. `typescript-eslint` couldn’t support 7.0 even if it wanted to—there was nothing stable to call into.
- **TypeScript 7.1**—the first release with the new modular IPC-based API (`typescript/sync`, `typescript/async`, `typescript/ast`)—only went stable **a week ago** (December 17, 2026).
- `typescript-eslint` already has an opt-in experimental backend (`projectService: { EXPERIMENTAL_backend: 'tsgo' }`, tracked in `#10940`), which you already benchmarked in ADR 0044. Even with it enabled, `typescript-eslint` 8.76.0 (and 8.77.0) still declares `typescript >=4.8.4 <6.1.0`, still loads the TS 6 facade, and runs ~1.6× slower over IPC on a small repo like this.

So it isn’t ESLint refusing to move—it’s that the upstream API it needed just stabilized seven days ago.

---

### 2. Do you actually need ESLint here?

Looking strictly at what `eslint.config.ts` does in *this* repo:

**Already covered by TypeScript 7.1 (`tsconfig.json`) or Prettier:**
- Unused locals/parameters (`noUnusedLocals`, `noUnusedParameters`)
- Null/index safety (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`)
- `consistent-type-imports` (largely redundant with `verbatimModuleSyntax: true`)
- Formatting (Prettier)

**Still *not* covered by `tsc --noEmit`:**
- **Type-aware correctness rules** from `strictTypeChecked` / `stylisticTypeChecked`—most notably `no-floating-promises`, `no-misused-promises`, `require-await`, `no-unnecessary-type-assertion`, `no-unsafe-*`. You actually use explicit `void` for fire-and-forget promises in `src/client/flipbookElement.ts`, `src/client/livePoller.ts`, `src/client/liveStatsElements.ts`, and `src/ssg/vitePlugin.ts`—which is a good sign that rule is actively keeping async handling honest.
- **Small repo-policy rules:** `no-console`, `no-empty` (allowing empty `catch {}`), and `kphoto/no-comments` (ADR 0033).

So the real question isn’t “do we need ESLint?”—it’s **“do we still want type-aware linting and a no-comments gate, especially on an AI-assisted repo?”** Yes, those rules catch real bugs cheaply. Whether *ESLint* has to be the tool running them is a separate choice.

---

### 3. Your three options right now

| Option | Removes TS 6 facade? | Keeps type-aware rules? | Trade-off |
| --- | --- | --- | --- |
| **A. Stay on ESLint + TS 6 facade (wait for `#10940`)** | Not yet | 100% (`strictTypeChecked`) | Zero churn. In your latest `check.sh` run, `lint` took **6 s** (less than Prettier’s 9 s, E2E’s 33 s, and `export.sh`’s 18 s). `typecheck` is already sub-second on TS 7.1.2. |
| **B. Switch to Oxlint (`tsgolint` or `tsrs` backend)** | **Yes** | Nearly all (59/61 rules with `tsgolint`; `tsrs` 7.1 just went stable Dec 18) | Drops ESLint, `typescript-eslint`, `jiti`, and `@typescript/typescript6`. Oxlint’s JS plugin API (alpha) is ESLint-v9-compatible, so your ~15-line `kphoto/no-comments` rule can likely run via `jsPlugins`—or move into `src/repoHygiene.test.ts`. Downsides: `jsPlugins` is still alpha, `tsrs` is a separate Rust reimplementation rather than Microsoft’s compiler (and `tsgolint` tracks TS 7.0), and ADR 0031 notes a standing preference for `typescript-eslint`. *(Biome is another option, though its type inference isn’t backed by `tsc` and covers fewer typed rules.)* |
| **C. Drop the linter (`tsc` 7.1 + Prettier + tests only)** | **Yes** | **No** | Simplest dependency graph by far, and you’d move the `.ts` comment check into `src/repoHygiene.test.ts`. Loses `no-floating-promises`, `no-unsafe-*`, `no-console`, etc. |

### Bottom line

If you’re asking purely on **engineering merit**: **keep ESLint for now (Option A)**—the TS 6 facade is invisible to your builds, `tsc` is already running TS 7.1.2 natively in under a second, and TS 7.1 only just gave `typescript-eslint` a stable target to build on. Revisit once `typescript-eslint` drops the `<6.1.0` peer requirement (per ADR 0044).

If you’re asking on **principle / cleanliness** (single compiler, no TS 6 facade sitting in `node_modules` for a toy showcase repo): **Option B (Oxlint + `tsrs` 7.1)** is the only path that drops the TS 6 facade today *without* giving up `no-floating-promises` and friends—just note that it trades a boring official compatibility facade for an alpha JS-plugin layer and a second (Rust) type checker.

*(Small side note from the dump: today is Dec 24 and both `typescript@7.1.2` and `@playwright/test@1.66.1` were published Dec 17, so the `npmPreapprovedPackages` block in `.yarnrc.yml` is now past the 72-hour gate and ready to be cleared out per ADR 0045 on your next bump.)*






































































































does that mean I can remove them all? can you give me the full file? 

```yml /home/kushal/src/ts/kphoto/.yarnrc.yml
enableGlobalCache: true

nodeLinker: node-modules

npmMinimalAgeGate: 4320

npmPreapprovedPackages:
  - typescript@7.1.2
  - '@typescript/typescript-*@7.1.2'
  - '@playwright/test@1.66.1'
  - playwright@1.66.1
  - playwright-core@1.66.1

```



**Verifying package publication timelines**

I am checking the precise release timestamps for TypeScript version 7.1.2 and Playwright packages 1.66.1 using search tools to ensure absolute accuracy regarding their deployment dates relative to today.

**Analyzing empty test array behavior**

I am evaluating how Vitest handles empty arrays passed to `it.each` when `npmPreapprovedPackages` is removed, specifically checking if this causes a test failure due to missing tests in the suite.

**Verify recent package publication dates**

I am confirming that both `typescript@7.1.2` and `@playwright/test@1.66.1` easily clear the 72-hour `npmMinimalAgeGate` threshold, having been published a week ago on December 17, 2026.

**Analyze test suite dynamics**

I am examining how removing `npmPreapprovedPackages` results in an empty entry block and zero registered tests within the `versionSync.test.ts` quarantine suite, ensuring Vitest handles the resulting empty test array correctly without failing the validation pipeline.

**Inspecting versionSync test suite**

I am now closely examining `src/versionSync.test.ts`, specifically focusing on the quarantine preapprovals block defined in ADR 0045 and checking the corresponding `tsconfig.json` and ESLint configurations to ensure test strictness and alignment.

**Parsing yarnrc configuration entries**

I am analyzing how the test suite processes `.yarnrc.yml` entries and validates exact version pins against devDependencies, noting the impact of empty array edge cases on test counts while keeping strict ADR 0033 formatting rules in mind.

Yes — you can remove the entire `npmPreapprovedPackages` block. Both `typescript@7.1.2` and `@playwright/test@1.66.1` (and their sibling packages) were published December 17–18, 2026, so as of December 24 they are well past the 72-hour (`4320`-minute) quarantine gate.

Here is the full `.yarnrc.yml`:

```yaml
enableGlobalCache: true

nodeLinker: node-modules

npmMinimalAgeGate: 4320
```

A couple of quick notes after saving it:
- **`src/versionSync.test.ts`:** With `npmPreapprovedPackages` removed, `entries` evaluates to `[]`, so the two `it.each(entries)` calls register 0 tests (the file will drop from 21 tests to 11) and keep passing. That test still guards the file automatically if you ever re-add a preapproval later.
- **Docs (optional):** Per ADR 0045, you may want to update the sentence in `README.md` that says *"today TypeScript 7.1.2 and Playwright 1.66.1"* so it stays accurate, then run `./check.sh`.









































