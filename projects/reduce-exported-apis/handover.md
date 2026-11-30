# Handover: reduce what the GA packages export (2026-11-30)

Written by gilderoy-93 before a rate limit. Read this whole file, then `spec.md`, `plan.md` and the slice contracts in this folder. The slice 3 contract (`slices/3-platform-paths.md`) is on the branch `reduce-exported-apis-platform-paths` until prisma/orm#31276 merges, and on `main` after.

Previous session's transcript, for any detail this file leaves out: `/Users/will/.claude/projects/-Users-will-Projects-prisma-orm--claude-worktrees-ga-compat-reduce-exports-7868bb/58b883b4-0a34-47d7-b4f0-d3ae225219b8.jsonl`. It is long; search it (for example with `grep` or `jq` over the `user` messages) rather than reading it whole.

## What the project is for

From release 8.0, every import path and exported name of a GA (generally available) Prisma 8 package must keep working until Prisma 9. Release 8.0 has not shipped, so this is the last point where we choose what to promise. The project makes each GA package publish only what we mean to keep, and makes sure nothing published is named "internal" (which tells a user "not for you" while the promise still covers it).

It is project 3 of stream 7 of the Prisma 8 GA compatibility plan. The GA plan lives on branch `planning/prisma-8-ga`, file `planning/plan.md`. The session coordinating the GA work is thucydides-56 (session id `local_3a52179f-44ee-4909-a23c-6e30572e1937`); raise conflicts with other GA streams there. Linear ticket for the whole project: TML-3979 (In Progress; do not close it until the project is done).

Key terms:
- **Facade / database package:** the one package an application installs, such as `@prisma/orm-postgres`.
- **Platform packages:** `@prisma/orm-framework`, `@prisma/orm-family-sql`, `@prisma/orm-target-postgres`, `@prisma/orm-toolchain`. Extensions and targets build on them. Each bundles several workspace packages (`@internal/*`) and publishes some of their modules as import paths, listed in `packages/0-shared/publish-surface/src/shells.ts`.
- **Package-level path:** a path such as `@prisma/orm-target-postgres/target` that re-exports a workspace package's modules. It is now built only from the subpaths `shells.ts` lists.
- **The API check (ADR 336):** each package has `api.txt` (generated list of everything it publishes) and `api-breaks.json` (one record per deliberate break against the last release, with a reason saying what the import changes to). `pnpm api:compat --only <pkgs>` compares with the last release; `pnpm api:check` checks `api.txt` matches the build.
- **Maturity levels (ADR 330):** names below GA inside a GA package carry `ea_` (functions) or `Ea_` (types).
- **The spec's five criteria** for keeping a path: a generated file imports it, an application imports it, an extension or target author needs it, another published package of ours imports it, or a file an earlier release wrote into users' repositories imports it. `audit.md` records the decision and evidence for every path; `audit/census.mjs` then `audit/build-audit.mjs` regenerate and check it.

## Where it stands

| Step | What | State |
| --- | --- | --- |
| 1 | Supabase builds on names any user can import | Merged, prisma/orm#31241 |
| 2 | Database packages forward only the paths an application uses | Merged, prisma/orm#31256 (2026-11-30) |
| 3 | Platform packages stop publishing 58 paths nothing outside them uses; no published name says "internal" | **prisma/orm#31276: approved by Will, in the merge queue, auto-merge on** |
| 4 | Tickets outside this repository (TML-3986 cli-engine, TML-3992 Composer, TML-3993 control plane) | Filed |
| 5 | Name-by-name review of the ~1,700 platform names nothing imports | Proposed; **waits for Will to agree its scope** |
| 6 | Published packages import each other by published names, and only a facade re-exports another package's names (joined with GA plan stream 6 row 19) | Planned; **Will said on 2026-11-30: do not start it** |

### First thing to do

Follow prisma/orm#31276 to the merge. It was approved and enqueued at d077045cad, then ejected: two integration tests failed in the queue (integration tests are skipped on pull requests and run only in the queue). The upgrade test read rc.25 from a git tag the queue's shallow checkout lacks, and the Mongo journey imported `singleLineDeclarations` from a path this branch narrowed. Both were fixed in 0bfcedf8e6 (a committed `fixtures/last-release-exports.json`, and a `snapshotDeclarations` helper in `test/utils/journey-workspace-helpers.ts`); the two test files and the integration package's typecheck and lint pass locally. Auto-merge was re-enabled after that push. Check whether it merged or was ejected again; run the integration test files a change touches locally before re-queueing, because PR CI does not run them. The merge queue does not notify when it ejects a pull request, so check `mergeQueueEntry` yourself:

```bash
gh api graphql -f query='query{repository(owner:"prisma",name:"orm"){pullRequest(number:31276){state mergeQueueEntry{state} reviewThreads(first:100){nodes{isResolved}}}}}'
```

If it is ejected: read the failing check, fix it on `reduce-exported-apis-platform-paths`, push through the `bot` remote, re-enable auto-merge (squash) and watch again. An approval stands after more commits. If `main` moved and conflicts: merge `origin/main` (never rebase), then `pnpm install` and `pnpm build --force` (Turbo's cache replays stale declarations after a dependency change; this caused a wrong `api.txt` once), `pnpm api:update`, and rerun the Lint job's steps. When it merges, tell Will in one line. Do not start step 6.

After the merge, also delete the handover branch this file is on (`handover/reduce-exported-apis-gilderoy-93`), or merge this file if Will wants it kept.

## What step 3 (#31276) did, and why

- Removed 58 paths counted against `main` (57 counted from rc.25; `adapter/capabilities` was added after rc.25 and never released). Framework 74→69, SQL family 69→54, PostgreSQL target 52→27, toolchain 32→19. About 570 names are no longer published anywhere.
- Package-level paths are built only from listed subpaths, so removing a module removes its names, not just its path. A test in `shells.test.ts` checks this.
- Renames: `utils/internal-error` → `utils/invariant-error`, `InternalError` → `InvariantError`, `isInternalError` → `isInvariantError`, marker `isPrismaInternalError` → `isPrismaInvariantError`, `PreparedStatementInternals` → `LoweredPreparedStatement`, the two param-ref mutators → `SqlRuntimeParamRefMutator` / `MongoRuntimeParamRefMutator`, Supabase's `SupabaseInternalDb` / `SupabaseExtensionContract` → `SupabaseSchemasDb` / `SupabaseSchemasContract`, `contract/internal/format-version` → `contract/stored-format`. `InvariantError` was chosen because ADR 239 calls the case "an invariant break"; a glossary entry separates it from migration data invariants.
- The `SqlRuntimeBase` members only Supabase uses got the `ea_` prefix. Six other Supabase-only protected members stay GA for step 5 to decide.
- The emitter's `emit`, `generateContractDts`, `getEmittedArtifactPaths` and the SQL family's `interpretPslDocumentToSqlContract` are no longer published; the control client replaces them, and the guide shows a type-checked example (`examples/prisma-8-demo/prisma/control-client-example.ts`, tested against the guide text).
- `relational-core/ast` is forwarded by the SQL facades again (reverses one step-2 decision), because the docs site's middleware pages build conditions from it.
- Fixed a bug that was on `main`: an installed toolchain never sent telemetry from `runOrmBin` (sender found by an unresolvable workspace name, and the bundled sender file was empty). Now found through the package import `#cli-telemetry-sender`, built as a private entry; a tarball test checks the event arrives.
- `@internal/extension-author-tools` deleted.
- New CI checks: `api:internal-names`, `api:signature-levels` (no GA signature names a type below GA; rule added to ADR 330), `api:break-reasons` (every destination a break reason names is published and holds what the reason claims), and `scripts/facade-readme-forwarding.mjs --check`.
- Upgrade guides and a script under `upgrade-instructions/pending/platform-paths-an-extension-uses/`. The script parses code with the project's TypeScript compiler. Its tables are generated by `scripts/generate-platform-paths-tables.mjs` from the rc.25 packages in `.api-compat/` (filled by `pnpm api:compat --only` the four platform packages); rerun it after merging `main`.
- Ten review rounds (system design plus code) ran; findings are fixed. The review files are gitignored, in the old worktree's `projects/reduce-exported-apis/slices/reviews/slice-3/`.

## Open items outside #31276

- Five docs site (prisma/web) pages: three still import paths step 2 removed and change in the docs pull request of the first release carrying steps 2 and 3. `plan.md` lists each page and its new import.
- Composer (TML-3992) and the control plane (TML-3993) must change their imports before upgrading to that release.
- 46 stored migration snapshots in the examples import a path no release since rc.12 publishes (see `plan.md`, "Other work nearby").
- `api:compat` cannot report a break record whose comparison is undecided; noted in `plan.md`.
- Step 5 needs Will's agreement on scope. Step 6 is planned in `plan.md`, starting with a spike on one family package; do not start it until Will says so.

## How to work here (Will's standing rules, short form; the full text is in the shared CLAUDE.md)

- Drive process. You orchestrate; implementers are Opus at medium effort, reviewers Opus at high effort, passed explicitly. You write specs, plans, ADRs and PR text yourself.
- Every PR: `/drive-code-review` (two reviewers) on the commit that merges; a fresh-reader review of title and description; an "API changes" section naming each package whose `api.txt` or records changed; its plan updates in the same PR; draft while fixes are coming; `Agent: <name>` above the attribution line.
- Run every build, install, typecheck, multi-package lint, `api:*` command and test through `lockf -t 3600 /Users/Shared/claude-shared/heavy-command.lock <command>`. Never a whole test suite; never `api:compat` without `--only`; never a whole-repository build in a loop. Put this in every brief, with the reason (other sessions share the machine; it crashed on 2026-11-26).
- No `/tmp`; use `wip/` in the worktree. Never kill processes by pattern.
- Push only through the `bot` remote. Commit with `git commit -s --trailer "Signed-off-by: Will Madden <madden@prisma.io>"` and end the message with the Co-Authored-By line. Update PR bodies with `gh api -X PATCH repos/prisma/orm/pulls/<n> -F body=@file`.
- A Bash hook rejects the three-letter npm CLI name in command text, direct vitest or biome calls, and `pnpm --filter integration-tests test <path>` (use `cd test/integration && pnpm test <file>`).
- Do not change `packages/1-framework` beyond removing or renaming exports.
- Plain English, brief. No question UI. No session cards or chips for follow-ups; record them in `plan.md`. Never call a decision "Will's ruling"; give your own reasoning.
