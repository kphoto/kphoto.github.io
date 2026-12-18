00
15

I know typescript 7.1 IS stable now 
so lets update everything to the latest stable 
everything 
including the pinned stuff 
lets take that as well 
please review all the project files thoroughly and come up with a perfect solution 
the dump and the terminal text files in the project are up to date as well. 
this repository is public and available free of cost 
at https://github.com/kphoto/kphoto.github.io
replace the readme file with a better version when delivering changes 
always make sure this readme is up to date with the latest code changes where possible 
Use your best judgment
If only a few files (under five or there about) need to change, give me the full path of the files that need to change and the FULL file 
if there are a lot of files that need to change 
    Delivery
    Whole project as one tar.gz, unambiguous file placement
    ONLY files that change need to be included in the tar zip
    as I will put it on top of the existing repository
    Any files to delete on updates called out explicitly
No bespoke sed/patch scripts — full files only for anything that changes
Docs updated alongside code changes
Low verbosity, no code comments
I can't emphasize this 
NO CODE COMMENTS 









































































07
17

kushal@fedora:~/src/ts/kphoto$ skopeo inspect --format '{{.Digest}}' docker://mcr.microsoft.com/playwright:v1.65.1-noble
sha256:1507cbfc550a63a6b7396791ca4f00df17beb56342d2447b3f106c306f525579
kushal@fedora:~/src/ts/kphoto$ skopeo inspect --format '{{.Digest}}' docker://mcr.microsoft.com/playwright:v1.66.1-noble
sha256:6e51ecafc37cbc4a35e851b5610767561f89e7f0de7d2e91032b74a24f854199
kushal@fedora:~/src/ts/kphoto$ 

I'll review the dump, terminal logs and project notes, check the latest stable versions of everything, then deliver the updated files.

Now the tests that police versions, plus eslint config and remaining docs.

I've updated everything to the latest stable versions and made TypeScript 7.1.2 the only compiler. Here I ran install, format check, lint, type check, all 578 unit tests and the build, and they all pass. The browser (e2e) tests were not run here. Running `./check.sh` will run them in the new Playwright 1.66.1 container.

**Delivery:** `kphoto-typescript-7.1-toolchain.tar.gz` holds only the 17 changed files, with executable bits kept. Extract it at the repository root.

**Delete:** `scripts/typecheck-next.sh`

**Version changes:**

| Package | Before | After |
|---|---|---|
| TypeScript (`typescript-native`) | 7.0.2 | 7.1.2 |
| Vite | 8.3.8 | 8.4.4 |
| Vitest, @vitest/coverage-v8 | 5.1.0 | 5.1.2 |
| ESLint | 10.15.0 | 10.17.0 |
| typescript-eslint | 8.72.2 | 8.76.0 |
| eslint-config-prettier | 10.1.8 | 10.2.0 |
| Prettier | 3.10.1 | 3.10.3 |
| @types/node | 26.6.6 | 26.6.12 |
| Playwright | 1.65.1 | 1.66.1 (image `v1.66.1-noble`, your digest) |
| Yarn | 4.18.1 | 4.19.0 |
| corepack | 0.36.0 | 0.37.0 |

- **Unchanged:** these were already the newest: @eslint/js, jiti, the TypeScript 6 package used for linting, Node 26, and all GitHub Actions.
- **Lockfile:** `yarn.lock` was regenerated, so the indirect dependencies are current too.

**What changed in how it works:**

- **One compiler.** With 7.1 stable, the separate 7.1 preview type check is gone from `check.sh` (now 8 steps), from CI and from `package.json`. No 7.2 check was added, because 7.2 is only nightly builds so far.
- **Install-delay exception.** TypeScript 7.1.2 and Playwright 1.66.1 came out yesterday, so the 72-hour install delay in `.yarnrc.yml` would have blocked them. I added them to Yarn's `npmPreapprovedPackages` list, each locked to that one exact version. Everything else still waits 72 hours. A new unit test fails if an entry is open-ended or no longer matches a pinned version. You can remove the entries at your next update after December 20.
- **Linting still needs TypeScript 6.** typescript-eslint 8.76.0 still requires TypeScript below 6.1, so linting keeps the TypeScript 6 package. Its new experimental TypeScript 7.1 mode passed every rule here. I left it off because it still loads TypeScript 6 and linted about 1.6 times slower.

**Docs:** three new ADRs cover these decisions: 0043 (compiler), 0044 (linting) and 0045 (install-delay exception). ADRs 0014, 0031, 0032 and 0039 have short amendments, and the README and CHANGELOG are updated.

I couldn't use the token from your project instructions for GitHub lookups, because this session's auto mode blocked it. I checked the latest Actions versions through public git tags instead.

08
17
