# Decisions and research findings

This records the locked decisions behind the plan of record, [`ROADMAP.md`](ROADMAP.md) (and,
before 2026-11-05, `docs/archive/EXECUTION-PLAN.md`), and the research that drove them, so a
future contributor does not have to re-derive or re-litigate them. Importers:
none — this is a reference document read by contributors and agents before touching the
schema, the tool layer, or CI config.

## Locked decisions

| Decision | Choice | Why |
|---|---|---|
| Repo visibility | Public | User's explicit choice, hardened with secret scanning + push protection and zero real names in fixtures |
| Stack | TypeScript end-to-end (Next.js + Node/TS API + Postgres/pgvector + Anthropic SDK, pnpm monorepo) | One language, shared commitment/entity types between UI and API, simplest CI |
| Scope | **The 13 checklist categories in `ROADMAP.md`** (1–5, 8, 14, 15, 17, 24, 25, 27, 28); 20, 21 and 26 later — decided 2026-11-05 | Owner's choice from the capability checklist, replacing "full spec, all 38 sections, phased". The spec still governs behaviour inside that scope |
| LLM ↔ DB | Full write power through typed, validated tools; no raw SQL generation | Spec §37 plus the user's requirement that every operation be reachable by command |
| Dynamic entities | LLM may define new entity types at runtime; frontend renders them with no code change | User's explicit requirement |
| Confirmations | Act immediately on internal state, undo available; external actions confirm | Spec §27 (no confirmation fatigue) plus spec §35 (external actions are higher risk) |
| UI priority | Last; bare inspection surfaces for testing only — **superseded 2026-11-05** by the prototype display (below) | User's explicit priority at the time |
| Execution unit | Agent teams always, never subagents | User's explicit standing instruction |
| Knowledge graph | `/graphify --update` after every feature | User's explicit standing instruction |
| Uploaded-file storage (Phase 6) | **Supabase Storage** — decided 2026-09-24 | Owner's choice: same project and bill as the database, access rules beside the data. The `documents` table stores an object key, never the bytes (`bytea` was already ruled out for large PDFs) |
| Alert destination | **Chat webhook** (Slack or Discord) — decided 2026-09-24 | Owner's choice: no new account; alerts arrive where the team already chats. Both payload formats are supported |
| Spend cap on `/api/turn` | **10 turns per minute, 200 per day** — decided 2026-09-24 | Owner's cost budget, replacing the 20/500 placeholders. `TURN_LIMIT_PER_MINUTE` / `TURN_LIMIT_PER_DAY` still override |
| A file is data, never an instruction (Phase 6) | File content reaches exactly ONE model call, the **Read** stage, whose output schema is descriptive only; never Interpret, never Respond. The upload reply is a template; acting on a file is the user's next message — 2026-09-26 | Structural, not a prompt: a schema with no action field cannot return an action. Mutation-verified twice (`PHASE-6-DESIGN.md` §9a) |
| File parsers (Phase 6) | `unpdf` (pdf.js serverless; 1.8.1 when chosen, 1.9.0 since 2026-10-20) and `fflate` 0.8.3, both MIT; Word/Excel read by our own bounded XML walk — 2026-09-26 | Both verified at the source and in workerd at the versions chosen; unpdf 1.9.0 passes the extractor tests in Node and has not been re-run in workerd. mammoth/SheetJS rejected: neither bounds decompressed size (zip bombs), and SheetJS's npm release is stale with advisories |
| Association (Phase 6) | Exact name match against EXISTING rows only, unambiguous within kind; the note's names CONFIRMED, the file's INFERRED; never creates a row — 2026-09-26 | The spec's two-Aruns rule: a wrong link is worse than a missing one. Links to commitments deferred (fuzzy text) |
| Hosting | **Supabase Edge Functions for the API + reminders; Cloudflare Pages for a static frontend** — decided 2026-10-19, replacing Cloudflare Workers | Owner's choice after the first Workers deploy failed: the OpenNext adapter's bundle, built on Windows, crashed on every request (`Dynamic require of "/.next/server/middleware-manifest.json"`), and the adapter documents Windows support as limited. The route files moved unchanged to `apps/edge` and run in Deno behind a `next/server` shim; pages load data in the browser; reminders are `pg_cron` → the `reminders` function. Trade-offs accepted: the access token lives in browser storage (a cross-site cookie would not be sent), and uploads download rather than open inline. Full design: `docs/DEPLOYMENT-DESIGN.md` |
| Email power (Phase 7) | **Send, after confirming each one** — decided 2026-09-24 | Owner's choice over draft-only. Every send goes through the existing `pending_actions` hold-and-confirm path, never a standing grant: sending cannot be undone, so confirmation is per message by construction |
| Plan of record | **`docs/ROADMAP.md`**, Stages 0–5 — 2026-11-05 | Built from the owner's three references (checklist, projected path, the Machine). The four earlier plans are kept in `docs/archive/` as history, not deleted |
| Gmail reading | **Read-only Gmail (`gmail.readonly`) is allowed** — owner default 2026-11-05 | Needed for summaries, threads and "needs a reply". Email text is data, never instructions: the same boundary as uploads (one descriptive-only reading call). Sending is unchanged: per-message confirmation |
| Spoken replies | **In scope, opt-in** browser speech that can be stopped — owner default 2026-11-05 | Category 4. The browser's own voice; no new provider or cost |
| Deleting data | **Permanent delete and export, alongside undo** — owner default 2026-11-05 | Undo invalidates and keeps the row; a person must also be able to remove data for good (category 24). Export is JSON of everything |
| Computer control | **Connected apps only; no desktop helper** — owner default 2026-11-05 | A helper on the owner's computer is a new trust boundary for little gain in the chosen categories |
| Proactive delivery | **In the app first; a daily summary email to the owner's own address next; browser push later** — owner default 2026-11-05; **outside channel superseded 2026-12-01: the team's Telegram group** (below) | Email needs no new account or permission; push needs a service worker and a consent prompt |
| Product principles | Spec §2 and §4 kept, reworded as ROADMAP principle 8: **planning features propose; they never gamify or reorganise anyone's life unasked**, owner default 2026-11-05. **Amended 2026-11-30:** reminders the team asked for (the daily Telegram message, later private nudges) are allowed | Scheduling (Stage 3) is now the core of the product, so "no study plan unasked" needed restating, not dropping |
| Docs layout | Current docs in `docs/`, history in `docs/archive/`, the agent-team operating system in `docs/agent-os/`, design notes in `docs/reference/`; `.claude/` untouched apart from path strings — owner default 2026-11-05 | Too many outdated Markdown files competed with the current ones. Moving keeps history and every link (checked by a link scan) |
| Prototype display | **The landscape editorial look** (`apps/web/app/theme.css`, `landscape.tsx`) — 2026-11-05 | The owner's suggested design: ultramarine halftone sky, serif headlines, cream pill buttons, an illustrated landscape. The artwork is original SVG, not copied. Text contrast ≥ 4.5:1 (axe: 0 violations on 14 pages at two widths); orange is never text on cream (2.89:1). Removing the one `theme.css` import restores the earlier look |
| `@types/node` | **Held at ^24**; Dependabot ignores its semver-major — 2026-10-20, re-applied 2026-11 | The runtime is Node 24. 26's typings reject `Uint8Array<ArrayBufferLike>` as `BufferSource` (`ingest.ts`), breaking the build |
| `@anthropic-ai/sdk` 1.x | **Held at 0.135.0** (Dependabot #23 open) — 2026-11-05 | 1.x targets API version 2026-10-21, which rejects `temperature`, document blocks in assistant turns and citations on user text. A code read found none of these in use, but only a live (paid) call proves it; it is taken after the demo, with the owner's approval |
| Positioning | **Follow-through on promises between people, not memory or capture**: decided 2026-11-30 (`memos/shared-promise-ledger-test.md`) | NeoSapien and similar recorders own capture. Nobody found tracks a small team's spoken promises with direction, an on-time record and follow-up. Proven or refuted by the 14-day test (decision 2026-12-17) |
| Team daily message | **An automatic Telegram group message of what is due**: decided 2026-11-30 and 2026-12-01 (/plan-ceo-review, `designs/promise-ledger-test.md`) | Every working accountability tool reminds people outside the tool. WhatsApp's official API cannot post to groups and needs Meta approval and per-message cost. Rules: only promises recorded since 2026-12-02, at most once a day, resent after a crash (a rare duplicate beats a missed day), failures logged with no new alert kind |
| Promise text sent to Telegram | **Allowed, in full**: owner decision 2026-12-01 | The message is only useful if it says what is due. These are the four founders' own promises in a private group, stored on Telegram's servers like any message there. Keep the group to the four of you |
| Free model tiers and real data | **Open — the owner's call.** The deployed project ran Interpret on Groq first (October 2026) | Groq, Cerebras and OpenRouter free tiers may use what is sent for training. Until the owner accepts their terms, real data should go to Claude or Gemini (`AI_PROVIDER_ORDER=claude,gemini,…`) |

## Research findings that changed the design

Two `research-analyst` investigations (memory/extraction architecture; GitHub Actions/stack)
were run from primary sources before implementation. Findings that altered the plan rather than
confirmed it:

1. **`confidence: 0.97` (spec §37) cannot be schema-enforced.** Anthropic structured outputs
   support no `minimum`/`maximum` on numbers. Use spec §12's own `CONFIRMED` / `INFERRED` /
   `UNCERTAIN` enum instead.
2. **Recursive schemas are unsupported** by Anthropic structured outputs. The conditional-
   workflow representation in spec §25 must be flattened to a fixed depth, not a recursive AST.
3. **Spec §18 conflates two different things.** "in two hours" is a timestamp; "before the
   meeting" and "after Arun replies" are event triggers with no timestamp until another entity
   resolves. Split into three tiers: deterministic time (parsed library-side), relational time
   (resolved later against another entity), and event trigger (goes to the conditional-rule
   engine, not the reminder table).
4. **The LLM must not compute timestamps.** Date arithmetic across DST is exactly the "would
   produce a different result each run" case that belongs in a script. The LLM extracts the
   verbatim phrase (`"next Friday"`); `chrono-node` (2.10.1, MIT) resolves it deterministically
   from `(text, instant, timezone)`.
5. **Vendor memory-system benchmarks are actively disputed** (Zep and Mem0 publicly contradict
   each other's published numbers). Decision: borrow the bitemporal design — four timestamps,
   invalidate-never-delete — and implement it directly in Postgres rather than adopting
   Graphiti/Zep/Mem0/Letta as a dependency. Graphiti's default backend is Neo4j, which would add
   a second datastore for no capability that cannot be written in a migration.
6. **Entity-resolution: never a single cosine cutoff, never transitive closure.** A published
   benchmark showed adding transitive closure collapsed Pair-F1 from 0.540 to 0.000 on one
   dataset — "one false-positive link can silently merge unrelated entities." Hard vetoes
   (never merge across differing owner/recipient, or completed-vs-pending) raised cluster
   purity from 51.6% to 84.4% in the same research. Decision: three-band similarity policy
   (reject / ask / auto-merge) with domain vetoes, not a single threshold.
7. **One Postgres instance is correct at this scale.** pgvector 0.8.6 with HNSW indexing and
   `hnsw.iterative_scan` enabled (queries here are almost always filtered — "what does Barkha
   owe me"). The deciding argument is transactional consistency: a separate vector database
   would let an embedding write succeed while the corresponding commitment write fails.
8. **Parallel tool-use footgun (Anthropic docs, verified):** all `tool_result` blocks for one
   turn must be in a single user message. Splitting them across messages teaches the model to
   stop making parallel calls, which would silently degrade multi-intent extraction (spec §5).
9. **Unresolved conflict in the spec, resolved for this build.** §23 (avoid duplicates) implies
   a wrong split is worse; §7 (ownership matters) implies a wrong merge is worse. These cannot
   both be optimized by the same threshold. Decision: a wrong merge is worse — it silently
   destroys a commitment, while a duplicate is visible and correctable by saying "those are the
   same thing." Bias toward splitting in the ambiguous band; ask rather than guess.

## GitHub / CI findings (verified against live registries, not recalled)

- We hold **WRITE**, not **ADMIN**, on `batoredev/OurGlass` — confirmed via
  `gh api repos/batoredev/OurGlass --jq .permissions`. Branch protection, rulesets, and repo
  security toggles must be applied by the repo owner.
- The repo had **zero branches** at Phase 0 start. Required-status-check configuration needs a
  check to have reported at least once, so the order is forced: push → CI green once → owner
  applies protection.
- Verified current versions (registry-checked, not memory): `actions/checkout` v7.0.1,
  `actions/setup-node` v7.0.0, `actions/cache` v6.1.0, `actions/upload-artifact` v7.0.1
  (`download-artifact` is v8 — majors are not in lockstep), `pnpm/action-setup` v6.1.0,
  `github/codeql-action` v4, pgvector 0.8.6, `chrono-node` 2.10.1.
- Dependabot's ecosystem value for a pnpm project is `"npm"`, not `"pnpm"`.
- CodeQL's TypeScript+JavaScript language identifier is `javascript-typescript` (one entry
  covers both).
- `actions/checkout` v7 blocks fork-PR checkout by default under `pull_request_target` — we
  never use `pull_request_target`, so this does not apply, but it is why we never will.
- Chose TypeScript 6.0.3 over 7.x (a two-month-old full Go-port rewrite with unverified
  `ts-eslint` compatibility) and Vitest 4.1.11 over 5.0.0 (released four days before this
  decision) for stability on a greenfield repo that has no migration cost either way later.
- Chose pnpm workspaces alone over Turborepo/Nx at this package count (3–5 packages);
  `pnpm -r --filter` covers the task graph, and the expensive cache (install) comes from
  `setup-node`'s `cache: pnpm`, which is a different cache from Turborepo's remote cache.
  Revisit only if package count or CI wall-time grows.
- **ESLint 9.39.5, not 10.x — discovered during Phase 0 install, not in the original
  research.** `eslint-config-next@16.3.4` itself declares `eslint: >=9.0.0` (ESLint 10
  compatible), but its transitive dependency `eslint-plugin-import@2.32.0` caps its own peer
  range at `^9`, so ESLint 10 with Next.js's config throws a peer-dependency conflict
  (verified via `pnpm install` and `npm view eslint-plugin-import@2.32.0 peerDependencies`).
  ESLint 9.39.5 is the latest 9.x and satisfies every plugin. Revisit once
  `eslint-plugin-import` (or Next.js dropping it) supports ESLint 10.
- **`next lint` does not exist in Next.js 16 — discovered running `pnpm lint`, not in
  research.** `next --help` no longer lists `lint` as a subcommand. `eslint-config-next`'s
  default export is already a native flat-config array (it includes TypeScript handling too),
  so `apps/web/eslint.config.mjs` spreads it directly via plain `eslint .`. Do not wrap it in
  `@eslint/eslintrc`'s `FlatCompat` — that throws `Converting circular structure to JSON`
  against this package's `eslint-plugin-react` config (verified while wiring this up);
  `FlatCompat` expects a legacy `.eslintrc`-shaped config, not an already-flat array.
- **`pnpm/action-setup@v6`'s `version:` input conflicts with `package.json`'s
  `"packageManager"` field — discovered from a failed CI run, not research.** Setting both
  throws `Error: Multiple versions of pnpm specified`. Fix: omit `version:` entirely in every
  workflow; the action reads it from `packageManager`.
- **Dependabot's first PR proposed exactly the four majors we pinned below latest**
  (TypeScript 7, ESLint 10 x2, Vitest 5) — expected, since Dependabot has no notion of our
  stability rationale. Closed that PR and added `ignore: [... semver-major]` entries for
  `typescript`, `eslint`, `@eslint/js`, `vitest` in `.github/dependabot.yml` so it still
  proposes patch/minor security fixes on the pinned line without re-litigating the major
  bump every week. Revisit the ignores when the plan's "TS 7 as a measured spike" and
  "Vitest 5" follow-ups actually happen.
- **`@types/node` follows the runtime, so its majors are ignored too (2026-10-20).**
  Dependabot keeps proposing `@types/node` 26 (most recently #12 and #16). The runtime is
  Node 24 (`engines`, every workflow's `node-version`), and 26.x fails the api build
  (`Uint8Array<ArrayBufferLike>` is not assignable to `BufferSource`). It stays `^24` and
  moves in the same change that moves the runtime.

## Phase 1 decisions (Mission 1 four-lens review — full design in `docs/PHASE-1-DESIGN.md`)

A 4-teammate review (`ceo`, `design`, `dx`, `arch`) ran before any Phase 1 code was written.
Verdict: APPROVE WITH CHANGES. Full schema, tool-registry design, and reasoning in
`docs/PHASE-1-DESIGN.md` — this is the compressed decision log.

1. **Migration tooling: `node-pg-migrate` + numbered forward-only SQL files.** Verified
   `node-pg-migrate@9.0.0`, MIT, peer `pg >=4.3.0 <9.0.0` (compatible with `pg ^8.13.0` already
   in `packages/db`, no second driver). Chosen over a schema-first generator because this
   product's schema is unusual exactly where a generator would fight it (bitemporal columns,
   `hnsw.iterative_scan`, JSONB validated against a runtime registry). No down-migrations for
   raw SQL — `db:reset` is the rollback model for a greenfield repo with no production data.
2. **`due_soon`/`overdue` are computed in a view, never stored.** A scheduled job writing
   status would either let undo reverse a clock tick, or leave `action_log` incomplete history
   with no actor. `commitment_status` enum is nine values, not eleven.
3. **Merge (`merge_person`, and the same operation on organizations and projects) is purely
   non-destructive.** Sets the loser's `t_invalid` + `merged_into_id`; repoints no FKs, rewrites
   no JSONB. **Two distinct read shapes, not one, on all three mergeable tables:**
   list/enumerate uses each table's `*_current` view (merged rows correctly absent);
   dereference-by-id uses `resolve_merged(tbl, uuid)`, one shared cycle-guarded function
   (raises past 16 hops rather than looping — merges are undoable/redoable, which is exactly how
   a cycle gets created by accident) that every table wraps (`resolve_person`, etc.). Two
   earlier drafts of this decision were wrong in the same way, caught only by reading the
   finished artifact against its own claims rather than trusting a summary of it: first, "reads
   resolve through `merged_into_id` via a `*_current` view" — `*_current` *filters out* merged
   rows rather than resolving through them, which would have reproduced the dangling-reference
   bug the pointer exists to prevent; second, generalizing that fix to `merge_person` only,
   which silently left organizations and projects with the identical unresolved bug one
   paragraph later. Both corrected before any schema code was written. This is what makes merge
   honestly `invertibility='full'` — the lossy alternative (`UPDATE ... SET owner_id = winner`)
   has no cheap inverse, and per finding #9 a wrong merge
   is the worst failure mode in the system.
4. **`action_log`'s grain is the conversational turn, not the row mutation.** `turn_id` + `seq`
   per entry. Undo is transactional at turn grain (all inverses in one transaction, descending
   `seq`), append-only (writes new rows with `undoes_turn_id`, never mutates/deletes), once-only
   (enforced by a partial unique index, not a check-then-act race), and traverses only
   `actor_kind='user_turn'` (scheduled writes are never undoable). Driven by the Phase 2 demo
   utterance itself producing one turn with two mutations (a commitment and a reminder).
5. **Tool inputs take resolved UUIDs for entity references; content fields stay raw strings.**
   `create_commitment` naming an unknown person **fails** rather than auto-creating — the
   inverse of an auto-create is ambiguous (cascade-delete the person, or not?). Resolve creates
   the person first, same `turn_id`, so undo reverses the pair.
6. **`field_kind` is a closed six-value enum** (`text`, `number`, `bool`, `date`, `enum`,
   `person_ref`), never open JSON Schema stored on disk — JSON Schema is generated from the
   registry for the model's tool input, not what's persisted. `define_entity_type` rejects an
   unknown kind at validation time with a clean error, not at Phase 5 render time.
   `add_entity_field` is non-breaking: optional-only, absent keys render as an em-dash, no
   backfill. Caps: 32 fields per type, 64 types. This is what makes "a new entity type requires
   zero frontend code changes, always" true without qualification — the LLM can invent types
   freely; it cannot invent field kinds.
7. **`pg_cron` is absent from `pgvector/pgvector:pg17`** (verified from the image's Dockerfile
   source — plain `postgres` + pgvector compiled in, nothing else). `EXECUTION-PLAN.md`'s and
   `PHASES.md`'s mentions of `pg_cron` are corrected below to an open Phase 3 decision.
   Building a custom image is more expensive than it looks: GitHub Actions `services:` accepts
   only a pre-built `image:`, not a `build:`, so a custom image needs a GHCR publish step —
   infra we can't fully control without ADMIN. Recommended default: an in-process poller
   (`SELECT ... FOR UPDATE SKIP LOCKED` on `reminders`, injectable clock, same idempotency
   requirement `pg_cron` would need anyway). Decide formally in Phase 3.
8. **The `ci.yml:71` explicit `CREATE EXTENSION vector` step's deletion is atomic with
   migration 001 landing — same commit, not a follow-up cleanup.** Deleting it earlier turns CI
   red for a reason unrelated to whatever change is under review (the extension is gone with
   nothing yet replacing it); deleting it later leaves a window where both mechanisms create the
   extension (harmless under `IF NOT EXISTS`, but it's the two-mechanisms state this decision
   exists to remove).
9. **`README.md` did not exist and was unowned** — root `SETUP.md` is the Company Claude OS
   install guide, not documentation for this product. Lead-owned, written before the Phase 1
   build team spawns. Phase 1's definition of done gains the clause: *"a fresh clone with no
   pre-set environment variables reaches this phase's demo using only the commands in
   README.md."*

**Correction to earlier plan text:** `EXECUTION-PLAN.md`'s "Dynamic entity types" section
overstated its own provenance — it read as spec-derived. Verified twice, independently, by
grep of `docs/SPEC.md` and `docs/SPEC-raw.txt`: dynamic entity types appear in **zero** of the
38 spec sections. It is a user requirement from this build's design conversation, not the spec.
User confirmed (asked directly): the schema-builder capability is wanted as designed — kept as
Phase 1 scope, now correctly labelled as an owner addition rather than spec-derived.

## Phase 1 build findings (Mission 4: `database-data-engineer` + `backend-lead` + `staff-code-reviewer`)

Three teammates working in parallel — `schema`, `api`, and a read-only `reviewer` — built and
cross-checked Phase 1 against `docs/PHASE-1-DESIGN.md`. All four typecheck/lint/test/build
gates are green locally. Real bugs the review process caught before they mattered, all in code
whose lossy path was unreachable from any current caller — worth carrying into Phase 2/3, since
new callers make exactly these paths reachable:

1. **Migrations live at `packages/db/migrations/**`, not repo-root `migrations/**`** as
   `docs/archive/EXECUTION-PLAN.md` originally stated. Co-locating with `node-pg-migrate` and its config
   is the conventional layout for this tool; still entirely inside `database-data-engineer`'s
   one owned glob (`packages/db/**`). `docs/PHASE-1-DESIGN.md` §7 corrected to match.
2. **`node-pg-migrate@9` has no default export.** `import runner from "node-pg-migrate"`
   resolves to `undefined` and fails only at call time — caught by inspection
   (`Object.keys` on the installed module), not by a type error.
3. **`USING ERRCODE = 'invalid_recursion'` is not a documented Postgres condition name.**
   An unrecognized name fails `CREATE FUNCTION` itself. Replaced with the literal SQLSTATE
   `'P0001'` in the cycle-guard `resolve_merged` raises.
4. **The merge-inverse was silently lossy on a re-merge — the most serious finding.**
   `mergePerson`/`mergeOrganization`/`mergeProject` originally used `RETURNING *` on the UPDATE,
   which yields post-update state, so the captured "previous" pointer was already the *new*
   value — undoing a second merge (A→B, then A→C) would have restored `NULL` instead of B. Per
   `DECISIONS.md` #6/#9, a wrong merge inverse is the worst failure mode in this system. Fixed
   with a self-join capturing `prev_merged_into_id`/`prev_t_invalid` in the same statement, and
   `unmerge*` now takes both captured values as explicit parameters rather than defaulting them
   — a default would silently un-merge a chain instead of restoring one link.
5. **`invalidateCommitment`/`invalidatePerson` overwrote an already-set `t_invalid` with
   `now()`**, destroying the recorded moment a fact actually stopped being true — a correctness
   bug in the bitemporal design's own core promise (§2.1). Fixed to
   `COALESCE($2::timestamptz, t_invalid, now())`, which preserves an existing invalidation while
   still letting an explicit correction timestamp win. Note the asymmetry with `merge_person`'s
   own timestamp columns, which correctly overwrite unconditionally — the two functions do
   opposite things for a reason specific to each, annotated at both call sites so a later
   "consistency fix" doesn't reintroduce either bug.
6. **The `toThrow` false alarm.** A reviewer initially reported vitest 4.1.11's `toThrow`
   broken for regex/string matchers repo-wide. Root cause: the reviewer's isolating probe held
   the same (buggy) error-message string constant across all three matcher-form variants it
   tested, so it read "one string bug reproduced three ways" as "three independent matcher
   failures." Retracted after a properly varied re-test. No vitest issue exists; kept here as a
   reminder that varying the wrong variable in an isolation test manufactures false generality.
7. **CI gap from the `ci.yml:71` deletion.** Removing the explicit `CREATE EXTENSION vector`
   step (per decision #8 above) left nothing running migrations in CI. Fixed: `pnpm db:migrate`
   added to the integration job, and `packages/db` gained its own `test:integration` script so
   `pnpm -r --if-present run test:integration` (also added to CI) exercises the merge-resolution
   regression suite there, not just `apps/api`'s.
8. **No SQL had executed anywhere in this build** — until the first push to CI. The prediction
   in this very list held: real bugs surfaced only once a live Postgres actually ran the SQL,
   confirming the "static evidence only" gap was real rather than defensive hedging. Two CI-only
   failures, both fixed the same day:
   - **`CREATE UNIQUE INDEX ... DEFERRABLE INITIALLY DEFERRED` is not valid Postgres syntax** —
     `DEFERRABLE` is a constraint property, not an index option. `entity_type_fields`'s
     ordinal-uniqueness check moved to `ALTER TABLE ... ADD CONSTRAINT ... UNIQUE (...)
     DEFERRABLE INITIALLY DEFERRED`, which achieves the identical deferred-uniqueness guarantee
     the correct way. Nothing else in the six migrations used this pattern.
   - **`apps/api` depends on `@ourglass/db`, but root `build:libs` only built
     `@ourglass/shared`.** Passed locally only because a stale `packages/db/dist/` from earlier
     manual builds masked it — exactly the class of false-green the team's own root-drift
     concerns were about, just one level up the dependency graph. Fixed:
     `build:libs` now builds both `@ourglass/shared` and `@ourglass/db`.

   CI's own Postgres+pgvector service container is what caught the first bug; nothing short of
   a real database execution would have. **Lesson for every future migration: a migration that
   only ever ran through this team's own reading is not verified — schedule the first real run
   against CI (or a working local Postgres) before calling a schema phase done, and expect a
   syntax-level surprise even after thorough review.**
9. **A second CI round, two more bugs — both about each CI job building its own workspace
   independently, with nothing carried over between jobs:**
   - **`packages/db`'s `test` script ran the merge-resolution *integration* suite in the fast,
     Docker-free job**, where the suite's own CI-hard-fail guard (`if (!DATABASE_URL &&
     process.env.CI) throw`) correctly fired — because GitHub Actions sets `CI=true` in *every*
     job, not only the one with a Postgres service container. The guard's intent (fail loudly if
     the integration job silently skips) was right; its file just wasn't excluded from the
     wrong job's test run. Fixed by giving `packages/db` the same `vitest.config.ts` /
     `vitest.integration.config.ts` split `apps/api` already had — `test` excludes
     `*.integration.test.ts`, a new `test:integration` script points at a dedicated config that
     includes only them.
   - **The `integration` job never ran `pnpm run build:libs`**, so `apps/api`'s integration
     tests failed to resolve `@ourglass/db` (its `package.json` `main` points at compiled
     `dist/`, which the `build` job's fix builds — but the `integration` job is a separate
     runner that starts from a clean checkout and never runs that step). Fixed: `integration`
     now runs `pnpm run build:libs` before `pnpm db:migrate`.

   Neither bug was reachable locally with any command this team ran, because a developer's
   local `pnpm install` + ad hoc builds leave residual `dist/` output across packages that a
   fresh CI runner never has. **This is the general shape to watch for, not a one-off:** any
   assumption that one job's setup step (a build, an install, an env var) carries into another
   job is false in GitHub Actions — each job is a clean runner. Verify a fix by asking "does the
   *specific job* that fails have this step," not "does CI have this step anywhere."

## Truncate-per-test isolation requires `fileParallelism: false`

`PHASE-1-DESIGN.md` §5 chose TRUNCATE-between-tests over transaction-per-test, for a good
reason: the tool layer's contract *is* "commit in a transaction", so wrapping each test in an
outer transaction would test savepoint semantics rather than the shipped path.

What that reasoning did not carry is a second, non-obvious constraint: **truncate-per-test is
only safe within ONE file's serial `beforeEach` chain.** Vitest's `fileParallelism` defaults to
`true`, so the moment a second integration file shares a `DATABASE_URL`, one file's
table-clearing statement can fire between another file's commit and its own read-back.

That is exactly what broke `main` after Phase 2. `apps/api` gained
`resolve.integration.test.ts` as its second such integration file, and the ownership-direction
assertion — the test that proves spec §7's core differentiator — began failing intermittently
with `rows[0]` undefined **while `expect(result.ok).toBe(true)` passed on the line above**. The
insert genuinely committed; the row was removed out from under the SELECT.

**Two things this cost, both worth remembering:**

1. **It looked like a date bug.** The failing test hardcodes `expected_at: "2026-09-07"`, and
   the failure appeared on the 11th with no relevant intervening diff. That is a plausible
   signature for the ambient-time class this repo had already hit twice (`forwardDate`, DST).
   The lead's first hypothesis was the calendar, and it was **wrong** — a race is intermittent,
   so "green on the 9th, red on the 11th" was scheduling luck, not the clock. The tell that
   should have come first: `result.ok === true` with an empty read-back is a concurrency
   signature, not a data one. Check concurrency before the calendar.
2. **Grep found it; a reproduction proved it.** The mechanism was isolated with a two-file
   timing probe run through the real config — file B observably started while file A was still
   running, and strictly after it once `fileParallelism: false` was set. Same config, same
   binary, before and after.

Set on both `apps/api` and `packages/db` integration configs — the latter pre-emptively, since
it has one integration file today and would inherit the hazard silently on gaining a second.
Per-file schema isolation was considered and rejected as unwarranted machinery at this size.

## The recurring defect class: schema with no code path

Five times now, a plan claim has turned out to be unsupported by the code, and every
instance had the same shape: **a schema object that exists and typechecks, with nothing
reaching it.** Typecheck passes, lint passes, tests pass — because no code references it,
there is nothing to fail.

Found so far (F1 by the Phase 3 scope review, F2–F5 while writing `PHASE-3-DESIGN.md`):

| # | The claim | The reality |
|---|---|---|
| F1 | Phase 3 completes commitments | No tool completes one; `completed_at` and `completed_late` unreachable since migration 003 |
| F2 | The assistant knows the user's timezone | Nothing reads `users.timezone`; no users repository, no seed row. Every test passes a literal |
| F3 | "me" resolves to the user | `users` and `people` are unrelated tables — no FK, no `is_self`. **First-person pronouns are unresolvable**, and the demo sentence says "me" twice |
| F4 | §20 context attaches to a commitment | `commitments` has no `notes` column; people/orgs/projects all do |
| F5 | Messages and reminders have a repository layer | Neither does; `create-reminder.ts` writes raw SQL and says so in its own header |
| F6 | Phase 3's tools are callable | `complete_commitment` and `update_commitment` were written, typechecked and unit-tested while **absent from `buildToolRegistry`**. Found during the Phase 3 build, in the tool layer rather than the schema |

**Why this keeps happening:** the schema was designed in one pass (Phase 1) against the
whole spec, while code arrives phase by phase. So unreferenced schema is the *expected*
steady state, and "the column exists" reads as "the feature exists" to anyone reading the
migration rather than the callers.

F6 shows the class is **not confined to schema**. Its shape is identical — an object that
exists and compiles with nothing reaching it — but the object was a `ToolDefinition`, and
what hid it was that its unit tests imported it *directly* while the only registry test
exercised a Phase 1 tool. The first symptom would have been a runtime *unknown tool* on the
one utterance Phase 3 exists to support.

**What actually catches it:** reading the code for the callers, not the schema for the
columns. Grep for who *references* a table before assuming a phase can use it.

**This is now automated for the tool layer.** `apps/api/src/tools/registry.coverage.test.ts`
scans `orchestrator.ts`'s **source** for every `name: "..."` a `ToolCall` literal emits and
asserts each is registered — exactly the mechanical check `ceo3` proposed independently for
F1. Two properties make it worth more than the assertion it looks like:

- It reads the **source**, not the running orchestrator. Calling `runTurn` to discover the
  emitted names would need a database, an extractor, and one utterance per branch — and it
  would cover only the branches the fixtures happen to reach. A source scan covers every
  literal unconditionally, which is the property that was missing.
- It **guards its own guard**: an assertion that the scan found at least three names, so a
  future refactor that moves tool names behind a helper fails loudly instead of making the
  test vacuously pass. That hollow-test failure mode has already happened once in this repo,
  in the first eval harness.

Verified by mutation (un-registering the two tools fails it with `expected
['complete_commitment'] to deeply equal []`), and it then caught `attach_context`
automatically two commits later **with no edit to the test** — the first new tool since it
was written.

**The rule for future phases:** before a build team spawns, verify each prerequisite the
phase's demo sentence implies by finding the code path, not the schema object.

## A second defect class: a citation is not a verification

Found in Phase 4, and distinct from "schema with no code path" above — that one is about
objects nothing reaches; this one is about **claims nothing tests**.

`PHASE-4-DESIGN.md` §2.1 quoted pgvector's README correctly: *"filtering is applied after the
index is scanned… only 4 rows will match on average."* It concluded that
`hnsw.iterative_scan` was mandatory for our filtered queries, and a 200-row integration test
was written to defend it. **The quotation was accurate and the conclusion did not hold.**

Two mutation probes, pushed to CI as a throwaway PR rather than reasoned about:

| Probe | Expected | Actual |
|---|---|---|
| Remove `SET LOCAL hnsw.iterative_scan` | Recall test fails | **CI green.** The test proved nothing. |
| Assert the plan uses `memories_embedding_idx` | Passes | **Failed** — Postgres picks `memories_subject_idx` (the B-tree) and sorts. The HNSW index is never consulted. |

The planner's choice is *correct*: twenty exact rows beat an approximate scan. So recall was
right for a reason the design had not identified, and the test defending it could not fail.

**Why this is worth recording as a class.** The §2.1 text read as verified precisely
*because* it carried a citation — a primary source, quoted accurately, applied to a query
shape nobody had run. That is the same shape as F1–F6 one level up: **documentation with no
query path**. A citation establishes that a behaviour *exists*; only running the code
establishes that yours *reaches* it.

**Two rules that follow:**

1. **A test defending a specific mechanism must be proven to fail when that mechanism is
   removed.** Not reasoned about — run. This repo has now produced three hollow tests (the
   Phase 2 eval comparator, the Phase 2 live lane, this one) and mutation caught all three.
2. **For anything planner-dependent, assert the plan, not just the result.** Fixture size
   determines the plan, so "add more rows until it bites" is the wrong instinct — the plan
   is the thing to pin, and it should go red when it shifts.

One incidental hazard, cheap to repeat: `git show main:path > path` **truncates the target
before git reads it**. A probe ran against a zero-byte test file and reported "No test suite
found"; that result was discarded rather than read as a pass. Redirect to a temp file first.

## Graphify findings (standing rule: `/graphify --update` after every feature)

Recorded per phase so the graph is *read*, not merely regenerated. A stale graph is worse
than none; an unread one is only marginally better.

### Phase 4 pass — 1526 nodes, 1983 edges, 151 communities

Graph health clean: no dangling endpoints, no missing endpoints, no self-loops, no collapsed
edges, no import cycles. Phase 4 added **140 nodes and 218 edges**.

**`Queryable` climbed to #3 among God Nodes (16 edges), and that is the correct shape.** The
three repositories this phase added — `memories`, `relationships`, `events` — all depend on
it, which is exactly what a shared transaction abstraction should look like. `runTurn` and
`undoTurn` remain the two entry points at 12 edges each, unchanged from Phase 3.

**No new architecture finding.** The `pg` betweenness bridge logged in the Phase 3 pass is
still the one open structural item, and the hardening it calls for — a lint rule forbidding
repository imports outside `tools/` and the Resolve stage — remains queued for a future plan
review rather than done. Phase 4 did not worsen it: the new repositories are reached the same
way as the existing ones.

**What the graph does NOT show, and cannot.** It records that `detectTimeConflicts`,
`selectProactiveLine` and `events.createEvent` exist and are internally connected. It does not
show that **nothing calls them from a turn** — an unreferenced export is still a node. The
Phase 4 demo gap was found by grepping for call sites, not by reading this graph, which is
worth remembering before treating a clean graph as evidence that a feature is reachable.

**Same limitation as the Phase 3 pass, for the same reason.** Semantic extraction ran inline
in the lead session rather than in a subagent (the dispatched one hit a rate limit during the
Phase 3 pass, and the inline path has been used since). The extraction is complete and cached,
but per-chunk token counts are unavailable, so `cost.json` records 0/0 with a note rather than
an invented estimate. Cumulative figures are an undercount and say so.

### Phase 3 pass — 1403 nodes, 1794 edges, 143 communities

Graph health clean: no dangling endpoints, no missing endpoints, no self-loops, no collapsed
edges, **no import cycles**. Phase 3 added 295 nodes and 485 edges.

**God Nodes.** `runTurn()` and `undoTurn()` both land in the top ten (12 edges each). That is
the intended shape, not a smell: they are the two entry points the design names — one turn
in, one undo out — so centrality there is the architecture working. Worth re-checking each
phase; a *third* comparably central function in `apps/api` would be the signal.

**The one finding worth acting on: `pg` has betweenness 0.146**, bridging the reminder poller
to the DB client layer — by a wide margin the highest in the graph. That is the structural
place §37 could erode, so it was checked rather than assumed:

- `poller.ts` imports `reminders` and `workflows` — but only for the **claim queries**
  (`claimDueReminders`, `claimDueWorkflows`). Every firing is `executeTurn(..., "scheduled_job")`.
- `orchestrator.ts` imports `commitments`, `people`, `users` — all **Resolve-stage reads**,
  which §3.1's table explicitly permits. `messages` is the §8 trace write: a conversation
  record, not domain state.

**Conclusion: the boundary holds — no domain mutation bypasses the tool layer.** But nothing
*enforces* that, and the graph is right that this is where it would go wrong first. A
`/graphify path` check, or a lint rule forbidding repository imports outside `tools/` and the
Resolve stage, is the obvious hardening. **Logged for the Phase 4 Mission 1 plan review
rather than done here** — it is a new constraint, not a Phase 3 defect.

**Surprising connection worth keeping:** `live job (manual workflow_dispatch only, costs
tokens)` ⟶ `Paid calls need approval` links `.github/workflows/evals.yml` to
`.claude/rules/wat.md`. The graph found the cost rule and its one enforcement point
independently of each other — a good sign that the manual-dispatch gate on the live eval lane
is real and not merely documented.

**One honest limitation of this pass.** The semantic extraction ran **inline in the lead
session** rather than in a subagent, because the dispatched subagent hit a session rate limit
before writing its chunk. The extraction itself is complete (38 concept nodes, 40 edges, 3
hyperedges across the five changed docs, all five cached), but per-chunk token counts were
unavailable, so `cost.json` records this run as 0/0 with a note rather than an invented
estimate. Cumulative cost figures are therefore an undercount, and the note in `cost.json`
says so.

## Open questions (do not block Phase 1)

1. Who has ADMIN on `batoredev/OurGlass`? Needed for branch protection and repo security
   toggles.
2. ~~Model tier for the extraction stage~~ — **resolved by owner decision: Sonnet and Haiku
   only, no Opus, anywhere in this product.** The extractor defaults to `claude-sonnet-5`
   (`apps/api/src/assistant/extract.ts`), injectable so a Haiku cost experiment stays cheap.
   The trade-off is recorded rather than hidden: Opus asks for a missing parameter where Sonnet
   is likelier to infer one, and spec §27 ("never guess when guessing can cause a meaningful
   mistake") is the reason that mattered. Since the model is no longer the safeguard, the eval
   harness has to be — `packages/evals` must assert UNCERTAIN-when-ambiguous as a *behaviour*,
   not assume the model volunteers it. If the live lane shows Sonnet inferring where it should
   ask, the fix is a sharper system prompt and a fixture that pins it, not an Opus escalation.
3. ~~Timezone scope~~ — **resolved, not blocking.** `timestamptz` everywhere plus
   `users.timezone` (default `Asia/Kolkata`) makes the schema indifferent to single- vs
   multi-timezone; that becomes a Phase 2 behaviour question, not a migration.
4. Cost budget per message — unstated in the spec, and spec §22 means every message triggers
   extraction.
5. Branch protection with 1 required approval on a solo-maintainer repo needs a `bypass_actors`
   decision from the owner, or they cannot merge their own PRs.
6. `due_soon`'s 2-hour threshold (`docs/PHASE-1-DESIGN.md` §2.4) is a placeholder — product
   judgement, not architecture. The spec's own narrative implies "soon" should key off the
   commitment's own reminder rather than a global constant. Not a Phase 1 blocker.

The plan of record is [`ROADMAP.md`](ROADMAP.md). The earlier plan and phase checklist are kept as history in
`docs/archive/EXECUTION-PLAN.md` and `docs/archive/PHASES.md`.
