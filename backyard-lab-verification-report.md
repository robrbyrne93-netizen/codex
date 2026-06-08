# Backyard Lab Knowledge Export — Live Verification Report

**Verification date:** 2026-06-08  
**Method:** GitHub MCP tools — search_repositories, search_code, search_pull_requests, search_issues  
**Constraint:** get_file_contents and list_pull_requests are blocked for Backyard-Lab repos in this session; all content verified via global search tools

---

## 1. REPO INVENTORY

### Confirmed Repos

| Repo | Visibility | Default Branch | Last Push | Description |
|------|-----------|---------------|-----------|-------------|
| Backyard-Lab/backyard-lab-os | **private** | main | 2026-06-05 | Backyard Lab OS — private founder operating system for product ideas through discovery, viability review, prototype handoff, AI-agent implementation, QA/QC, beta readiness, launch readiness, lifecycle management, etc. |
| Backyard-Lab/Construction-Photo-Decision-Engine | **private** | main | 2026-06-07 | A rule-governed photo acceptance and disclosure system for construction progress documentation |
| Backyard-Lab/v1-outdoor-planning | **private** | main | 2026-05-20 | (no description) — TypeScript, Expo/React Native mobile app |
| Backyard-Lab/backyard-lab-github-mcp-readonly | **internal** ⚠️ | main | 2026-06-07 | (no description) |
| Backyard-Lab/ClaimStart | **private** | main | 2026-05-13 | (no description in repo metadata) |

**Total org repos:** 5  
**Missing from export:** None  
**Unexpected repos:** None  

⚠️ **DISCREPANCY:** `backyard-lab-github-mcp-readonly` is marked **internal** (org-wide visibility), not private. The knowledge export may have described it as private.

---

## 2. BACKYARD-LAB-OS — PR SEQUENCE VERIFICATION

All 11 PRs confirmed. All are **merged**. Merge timestamp confirms via `pull_request.merged_at`.

| PR | Actual Title | Status | Merged At | Export Description Match |
|----|-------------|--------|-----------|--------------------------|
| #119 | Add Activation Authorization Matrix and Activation Approval Record Template | **MERGED** | 2026-06-01 | ✓ matches |
| #120 | Draft activation approval records for initial OS operating tracks | **MERGED** | 2026-06-01 | Partial — export says "ACT-2026-001 through ACT-2026-005"; identifiers likely in PR body, not title |
| #121 | Add GPT shell registration records and QA/QC entries for Backyard Lab OS | **MERGED** | 2026-06-01 | ✓ matches |
| #122 | Add documentation-only GPT shell evaluation records for five private no-tool shells | **MERGED** | 2026-06-01 | ✓ matches |
| #123 | Add documentation-only restricted manual-use pilot plan for five private no-tool GPT shells | **MERGED** | 2026-06-01 | ✓ matches |
| #125 | Add RMUP-2026-001 restricted manual-use pilot results, QA/QC review, and index/evidence entries | **MERGED** | 2026-06-01 | ✓ matches |
| #126 | Add owner decision record for continued restricted manual-use GPT support | **MERGED** | 2026-06-01 | ✓ matches |
| #127 | Add operating procedures for core Backyard Lab OS institutions | **MERGED** | 2026-06-02 | ✓ matches (export: "Core institution operating procedures") |
| #128 | Add CIPDR-2026-001 dry-run results (docs-only) | **MERGED** | 2026-06-02 | ✓ matches (export: "Core Institution Procedure-Use Dry Run 001 results") |
| #129 | Add Agent Builder readiness plan for private no-tool OS support agents | **MERGED** | 2026-06-02 | ✓ matches |
| #130 | Add owner approval record for draft no-tool Agent Builder configurations | **MERGED** | 2026-06-02 | ✓ matches (export: "Owner approval for manual creation of draft private no-tool OpenAI Agent Builder configurations") |

### PR Not in Export

**PR #124** — "Add restricted manual-use pilot results for five private no-tool GPT shells" — **CLOSED WITHOUT MERGE**. This was an earlier draft attempt at the same scope as #125. It was closed and superseded; #125 is the merged record.

### PRs Beyond the Export's Horizon

Ten additional PRs (#131–#140) all **merged**, extending the sequence to 2026-06-05:

| PR | Title | Merged At |
|----|-------|-----------|
| #131 | Add Agent SDK planning scaffold for private no-tool OS support agents | 2026-06-02 |
| #132 | Add owner approval record for non-executed Agent SDK scaffold file creation | 2026-06-02 |
| #133 | Add non-executed Agent SDK scaffold files for private no-tool OS support agents | 2026-06-02 |
| #134 | Add configuration evidence for draft private no-tool Agent Builder agents | 2026-06-02 |
| #135 | Add no-tool Agent Builder configuration evaluation results | 2026-06-02 |
| #136 | Add owner decision record for active internal manual support use of no-tool Agent Builder agents | 2026-06-02 |
| #137 | Add read-only GitHub support pilot plan for selected Agent Builder agents | 2026-06-02 |
| #138 | Add owner authorization for pre-public internal Agent Builder use and read-only GitHub pilot execution | 2026-06-03 |
| #139 | Add owned read-only GitHub MCP server pilot plan for Agent Builder | 2026-06-04 |
| #140 | Approve owned read-only GitHub MCP server scaffold implementation | 2026-06-05 |

### OS Open PRs and Issues

- **Open PRs:** 0 (all 50 PRs returned in search results are closed/merged; search total_count = 87 so ~37 earlier PRs exist below #86, all closed)
- **Open Issues:** 21 (from repo metadata)
- **HEAD commit SHA on main:** CANNOT VERIFY (get_file_contents blocked)

---

## 3. CONSTRUCTION-PHOTO-DECISION-ENGINE (ReportReady Photos)

### 3a. PR and Issue Status

**PR #55** — "Add OSHA-informed internal safety screening workflow documentation"  
→ **MERGED** on 2026-06-05T16:54:20Z ✓

**PR #58** — Actual title: "Add QA/QC test matrix for OSHA-informed safety screening"  
→ **MERGED** on 2026-06-06T04:25:39Z  
→ ⚠️ **TITLE DISCREPANCY:** Knowledge export describes this as "QA/QC test matrix, evidence log template, activation-readiness checklist." The actual PR title names only the QA/QC test matrix. The additional items (evidence log template, activation-readiness checklist) may be in the PR body or may not exist in this PR.

**Issue #52** — "Plan OSHA-informed internal safety screening workflow for ReportReady Photos"  
→ **CLOSED** ✓

**Open PRs (not in export):**
- PR #67 — "Create internal real-photo upload test execution authorization record" — **OPEN**

**Open Issues (not in export):**
- Issue #62 — "Implement internal agent-orchestrated real-photo review prototype using stacked PRs" — **OPEN**
- Issue #63 — "Implement internal safety concern screening coordinator agent using stacked PRs" — **OPEN**

**Repo has 3 open issues total** (consistent with repo metadata showing open_issues_count: 3).

**Full closed issue list for reference (20 issues total, 18 closed):**
#7, #9, #15, #17, #19, #21, #30, #31, #33, #35, #37, #46, #47, #48, #49, #50, #52, #60 — all closed.

**Full PR count:** 68 PRs total. Most merged. Closed-without-merge PRs: #4, #5, #10, #13, #23, #24 (early development iterations superseded by later PRs).

---

### 3b. AI Adapter Status

**File:** `src/server/adapters/aiAdapter.ts`  
**Classification: SCAFFOLD — NEVER MAKES A REAL API CALL**

Behavior, exhaustively verified from source:

| Condition | Status returned | What it returns |
|-----------|----------------|----------------|
| `MOCK_AI_ENABLED=true` (default) | `'mock_mode'` | One hardcoded fake observation: category=image_quality, candidateLabel="Candidate subject visibility concern", confidence=0.42 |
| `MOCK_AI_ENABLED=false` AND `OPENAI_API_KEY` missing | `'live_not_configured'` | One placeholder observation: candidateLabel="Candidate context incomplete; qualified review recommended", confidence=0.2 |
| `MOCK_AI_ENABLED=false` AND `OPENAI_API_KEY` present | `'live_failed_adapter_scaffold'` | One placeholder observation: "Live image payload is not yet wired for server-side model ingestion in this phase.", confidence=0.2 |

**In all three branches, the function returns without making any HTTP call.** No `fetch()`, no SDK call, no POST to OpenAI exists in this file.

Provider referenced: OpenAI  
Model: `OPENAI_VISION_MODEL` env var (set but never passed to any call)  
Endpoint: None — the "live" branch explicitly says the image payload is not yet wired.

---

### 3c. Tech Stack

From package.json fragments and CI config:

- **name:** construction-photo-decision-engine  
- **version:** 0.1.0  
- **type:** module  
- **Framework:** React 18.3.1 + Vite (confirmed from dev script "dev": "vite" and deps react ^18.3.1, react-dom ^18.3.1)  
- **Language:** TypeScript ^5.9.2  
- **devDependencies confirmed:** @types/react ^18.3.5, @types/react-dom ^18.3.1  
- **Node version in CI:** 22 (Node 22 with npm cache)  
- **OpenAI SDK (`openai` npm package):** NOT FOUND in search results — OPENAI_API_KEY is referenced as `process.env.OPENAI_API_KEY` but no `import OpenAI` or `from 'openai'` found — no SDK dependency confirmed  
- **Anthropic SDK:** ZERO references  
- **Full dependency list (runtime + dev):** CANNOT FULLY VERIFY — get_file_contents is blocked; remaining deps could not be enumerated via search_code

---

### 3d. Database and Storage

**Supabase:** Configured. Multiple source files and docs reference it.

**Environment variables:**
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY` (server-only)
- `SUPABASE_ANON_KEY` (client-side)
- `SUPABASE_STORAGE_BUCKET` (defaults to `construction-photo-originals`)
- `MOCK_AI_ENABLED` (defaults to `'true'`)
- `OPENAI_API_KEY` (server-only)
- `OPENAI_VISION_MODEL`
- `MAX_UPLOAD_BYTES` (defaults to 10485760 = 10 MB)

**Migration file:** `supabase/migrations/20260520_phase3a_foundation.sql`  
Scope: tables for projects, photos, evaluations, feedback, audit events (described in README as "Supabase migration scaffold").  
Content: CANNOT VERIFY (get_file_contents blocked).

**Storage bucket:** `construction-photo-originals` (default, configurable via env var).  
Storage type: private Supabase bucket (described as "private originals bucket" in README).

**.env.example / .env.sample:** Not found via search.

---

### 3e. Deployment

**Homepage:** `https://reportready-photos.vercel.app` (from repository metadata)  
**Platform:** Vercel (confirmed via PR titles: "Install Vercel Speed Insights", "Install Vercel Web Analytics", "Hotfix: Harden /api/status and pin Vercel Node runtime")  
**Pattern:** Vercel serverless functions in `/api/` directory (`api/status.ts`, `api/projects.ts`, `api/photos.ts` confirmed via search)  
**vercel.json:** Not found via search_code — either absent or not indexed.  
**Build output target:** CANNOT VERIFY — vite.config.ts not found via search.

---

### 3f. CI/CD

**File:** `.github/workflows/ci.yml` — single workflow file confirmed; no others found.

**Triggers:**
- `push` to `main`  
- `push` to `feat/phase-4c-catalog-runtime-integration`  
- (pull_request trigger not confirmed for this repo from available data)

**Steps:**
1. `actions/checkout@v4`
2. Node 22 setup with npm cache
3. `npm ci`
4. `npm run typecheck`
5. `npm run test`
6. `npm run build`

---

### 3g. Key Source Files

**Deterministic routing engine:** EXISTS  
- **File:** `src/catalog/reportReadyPhotoCatalog.ts`  
- Function: `getDeterministicRouteFromEffects(effects)` — applies precedence ordering over catalog rule effects  
- Logic: blocked concerns > human review required > retake required > disclosure required > report ready  
- Outcomes: `REPORT_READY`, `RETAKE_RECOMMENDED`, `QUALIFIED_REVIEW_REQUIRED`, `EXCLUDE_FROM_EXTERNAL_REPORT`  
- Design constraint: "AI observations must not directly set final routing. They are inputs to deterministic routing."  
- Supporting file: `src/ui/workflow.ts` — imports `RoutingOutcome` and `mapLegacyDecisionToRoutingOutcome()`

**Photo upload flow:** EXISTS  
- Vercel serverless route: `api/photos.ts` (referenced in code search results)  
- Source: `src/ui/workflow.ts` handles upload state transitions  

**Report package builder:** PLANNED, NOT FULLY IMPLEMENTED  
- Described in `docs/standards/reportready-photos-implementation-priorities.md` and `docs/design/phase-3-ui-ux-standards.md` as a distinct UI surface  
- Component referenced: `ReportPackageSummary` (in UI standards doc)  
- Static mock UI plan marks the `/reports/:reportId` route as "Planning only" — export/generation explicitly disabled  
- No implemented export/generation code found via search

**OPENAI_API_KEY references:**  
`api/status.ts`, `src/server/liveMode.ts`, `src/server/adapters/aiAdapter.ts`, `api/projects.ts`, `src/server/config.ts`, docs/setup/, README.md, tests/ (5+ test files)

**ANTHROPIC_API_KEY references:** ZERO

---

## 4. YARDSTART (v1-outdoor-planning)

**Root package.json:**
- name: v1-outdoor-planning
- version: 0.1.4
- description: "Minimal repository bootstrap scaffold for V1 Outdoor Planning."
- engines: node >=20

**Root dependencies (confirmed):**
- expo ~52.0.0
- react ^18.3.1
- react-native ^0.76.9
- react-native-web ^0.19.13

**Root devDependencies (partial):**
- @eslint/js ^9.13.0
- (others not fully enumerable via search_code)

**Sub-packages confirmed:**
- `apps/api/package.json` — name: @v1-outdoor-planning/api, version: 0.1.0, "Minimal API landing zone scaffold"
- `packages/contracts/package.json` — name: @v1-outdoor-planning/contracts, version: 0.1.0, "Shared contract surface"
- `apps/mobile` — exists (referenced in docs as excluded from OPENAI_API_KEY placement)

**Active vs placeholder surfaces:**
- `apps/api`: ACTIVE — has real TypeScript source files including live OpenAI runtime
- `apps/mobile`: ACTIVE (Expo app, referenced extensively) but AI disabled on mobile
- `packages/contracts`: ACTIVE (shared type contracts)
- No `apps/web` or similar found

**Live OpenAI API call — CONFIRMED:**
- File: `apps/api/src/openAiDevRuntime.ts`
- Endpoint: `POST https://api.openai.com/v1/responses` (Responses API, NOT Chat Completions)
- Model: `gpt-4.1-mini`
- System prompt excerpt: "You are YardStart bounded homeowner guidance. Never provide authoritative contractor, permit, survey, drainage, code, quote, or construction instructions."
- Auth: `OPENAI_API_KEY` from process.env
- Pattern: Backend-mediated (API only, not exposed to mobile)
- Fails-closed behavior: returns 'unavailable' when OPENAI_API_KEY is missing or empty

**Supporting files:**
- `apps/api/src/openAiDevProvider.ts` — provider status/mode abstraction
- `apps/api/tests/openAiDevRuntime.test.ts`, `openAiDevProvider.test.ts`, `openAiExposureBoundary.test.ts`, `betaReadinessStatus.test.ts` — test suite

**ANTHROPIC_API_KEY:** ZERO references anywhere.

**Version mismatch check:**
- Root package.json: 0.1.4
- apps/api: 0.1.0
- packages/contracts: 0.1.0
- This is intentional — sub-packages have independent versioning. Not a mismatch per se, but versions are not synchronized. package-lock.json content CANNOT VERIFY.

**CI/CD:**
- File: `.github/workflows/ci.yml`
- Trigger: `pull_request` (any branch), `push` to `main`
- Steps confirmed: typecheck (`npm run typecheck`), build (`npm run build`)
- Full step list: CANNOT FULLY VERIFY

**HEAD commit SHA on main:** CANNOT VERIFY (get_file_contents blocked)  
**Open issues:** 26 (from repo metadata)  
**Open PRs:** 0 found in search (search returned only CPDE PRs in targeted query)

---

## 5. MCP SCAFFOLD (backyard-lab-github-mcp-readonly)

**package.json:**
- name: backyard-lab-github-mcp-readonly
- version: 0.1.0
- description: "Initial private/internal non-deployed read-only GitHub MCP server scaffold for Backyard Lab OS access."
- type: module
- Full dependency list: CANNOT VERIFY (get_file_contents blocked; search_code returned only name/description fragments)

**MCP SDK Status:**
```typescript
export const MCP_SDK_DEPENDENCY_STATUS = 'unverified';
```
The `@modelcontextprotocol/sdk` or equivalent MCP npm package is NOT confirmed installed. The constant `'unverified'` is an explicit marker in the code itself.

**GitHub Client — NOT wired:**
```typescript
export class UnconfiguredReadOnlyGitHubClient implements ReadOnlyGitHubClient {
  private unavailable(): never {
    throw new Error(
      'GitHub client is not configured. Live GitHub access requires separate owner approval.'
    );
  }
  // All interface methods delegate to unavailable()
}
```
Every method on the GitHub client throws. **This is a compile-safe placeholder with no live GitHub API capability.**

**Tool Definitions (complete list — 6 tools):**
```
1. get_repository_metadata      — "Read metadata for Backyard-Lab/backyard-lab-os only."
2. get_pull_request_metadata    — "Read metadata for one pull request in Backyard-Lab/backyard-lab-os only."
3. list_pull_request_files      — "List changed filenames for one pull request in Backyard-Lab/backyard-lab-os only."
4. list_recent_pull_requests    — "List recent pull requests in Backyard-Lab/backyard-lab-os only."
5. get_file_contents            — "Read approved documentation-oriented files in Backyard-Lab/backyard-lab-os only."
6. list_branches                — "List branch metadata in Backyard-Lab/backyard-lab-os only."
```

**Access Profile (`src/config/access-profile.readonly-os.ts`):**
- name: 'readonly-os'
- owner: 'Backyard-Lab'
- repo: 'backyard-lab-os' (single-repo scope — OS repo only, not other products)
- allowedHttpMethods: ['GET']
- allowedOperationClass: 'read'
- mutationOperations: []
- allowedActions: ['get_repository_metadata', 'get_pull_request_metadata', 'list_pull_request_files', ...] (full list not retrieved but matches tool definitions above)
- Explicitly excluded: 'third-party repositories', 'public repositories outside approved scope'

**Policy enforcement layers:**
- `src/policy/repository-allowlist.ts` — enforces owner === 'Backyard-Lab'
- `src/policy/method-allowlist.ts` — enforces HTTP method in ['GET']
- `src/policy/action-allowlist.ts` — enforces operation class = 'read'
- `src/audit/logger.ts` — audit logging

**Live credentials, network calls, deployed endpoints:** NONE. The GitHub client throws before any network call. No deployment configuration found.

**File path allowlist:** Not found as a separate structure; access is scoped by allowed action names and repo/owner checks.

---

## 6. CLAIMSTART

**EXISTS:** Yes — `Backyard-Lab/ClaimStart`

**Repository metadata:**
- Visibility: private
- Last push: 2026-05-13
- Language: TypeScript
- Open issues: 0

**Package.json:**
- name: claimstart, version: 0.1.0, type: module, private: true
- description: "Trust-first claim preparation product scaffold for independent insurance agencies."

**Source files:**
- `src/domain.ts` — domain types: ClaimType, ClaimFact, ClaimCautionFlag, ClaimNextStep, ClaimAssumption, ClaimPreparationInput, CLAIMSTART_BOUNDARY_STATEMENT
- `src/rules.ts` — claim preparation rules
- `src/index.ts` — re-exports domain and rules
- `tsconfig.json` — target ES2022, moduleResolution Bundler, strict: true, noUncheckedIndexedAccess: true

**ClaimType values:** water_damage, storm_wind_hail, fire_smoke, theft_vandalism, lightning_electrical, other_unknown

**Documentation:**
- `docs/pilots/00-manual-pilot-plan.md`
- `docs/pilots/01-claim-preparation-packet-template.md`
- `docs/guardrails/00-claims-and-ai-boundaries.md`
- `docs/delivery/00-initial-roadmap.md`

**State:** Pure TypeScript domain library. No API calls, no live integrations, no HTTP calls. Pre-production / manual pilot phase.

---

## 7. CROSS-REPO AI INTEGRATION AUDIT

### OPENAI_API_KEY References (19 files across 3 repos)

**Construction-Photo-Decision-Engine (9 files):**
- `api/status.ts` — liveness check: reads env var to report service mode
- `src/server/liveMode.ts` — `hasRequiredLiveEnv()`: Boolean(SUPABASE_URL && SUPABASE_SERVICE_ROLE_KEY && OPENAI_API_KEY)
- `src/server/adapters/aiAdapter.ts` — reads key; NEVER makes live call (see §3b)
- `api/projects.ts` — service mode resolver: requires key for live-service mode
- `src/server/config.ts` — `isMockAiEnabled()` function
- `docs/setup/phase-3a-infrastructure-foundation.md` — setup documentation
- `README.md` — env var reference
- `tests/phase3cRoutes.test.ts`, `tests/statusAndValidation.test.ts`, `tests/liveModeSupabaseWiring.test.ts` — test env manipulation

**v1-outdoor-planning (7 files):**
- `apps/api/src/openAiDevRuntime.ts` — **LIVE CALL** (see §4)
- `apps/api/src/openAiDevProvider.ts` — provider interface/metadata
- `apps/api/tests/openAiDevRuntime.test.ts` — "fails closed when OPENAI_API_KEY is missing"
- `apps/api/tests/openAiDevProvider.test.ts` — provider status tests
- `apps/api/tests/betaReadinessStatus.test.ts` — runtime AI disabled in beta status
- `apps/api/tests/openAiExposureBoundary.test.ts` — "does not expose OPENAI_API_KEY in mobile app config extra"
- `docs/release/ai-002-openai-dev-runtime.md` — release documentation
- `docs/release/beta-ios-001-founder-internal-test.md` — beta release notes

**backyard-lab-os (2 files, documentation only):**
- `docs/qaqc/agent-sdk-scaffold-file-creation-approval-qaqc.md` — QA record confirming the approval PROHIBITS OPENAI_API_KEY configuration
- `docs/activation/agent-sdk/decisions/agent-sdk-scaffold-file-creation-approval.md` — owner decision record prohibiting API key configuration

### ANTHROPIC_API_KEY References
**ZERO** across all 5 repos.

### api.openai.com HTTP calls
**ONE confirmed live endpoint:**
- `v1-outdoor-planning/apps/api/src/openAiDevRuntime.ts` → `POST https://api.openai.com/v1/responses`
- Model: `gpt-4.1-mini`
- Pattern: fetch() with application/json body, backend-only

### api.anthropic.com HTTP calls
**ZERO** across all repos.

### OpenAI SDK npm imports
**ZERO** — v1-outdoor-planning uses raw `fetch()` to the Responses API endpoint. CPDE references OPENAI_API_KEY but has no SDK import in any found file.

### Anthropic SDK imports
**ZERO**

### Embeddings, Vector Stores, Fine-tuned Models, Image Generation
**NONE FOUND** in any repo.

### Streaming API Usage
**NONE FOUND** — no `stream: true`, `ReadableStream`, or SSE patterns found in search results.

---

## 8. DISCREPANCIES

Numbered and ordered by severity.

**D1 — aiAdapter is a complete non-functional scaffold (critical if export claims otherwise)**  
The knowledge export may describe the AI adapter as "partially working" or "scaffolded with fallback." In reality: even with `MOCK_AI_ENABLED=false` AND a valid `OPENAI_API_KEY`, the function explicitly returns a placeholder observation with message "Live image payload is not yet wired for server-side model ingestion in this phase." No HTTP call is ever issued.

**D2 — PRs #131–#140 exist and are all merged (export stops at #130)**  
Ten additional merged PRs document: Agent SDK scaffold, non-executed Agent SDK files, Agent Builder configuration evidence, evaluation results, active-use decision record, GitHub support pilot plan, owner authorization, MCP pilot plan, and MCP scaffold approval. These represent substantial work not reflected in the knowledge export.

**D3 — PR #58 title differs from export description**  
Export: "QA/QC test matrix, evidence log template, activation-readiness checklist."  
Actual PR title: "Add QA/QC test matrix for OSHA-informed safety screening."  
The additional items may exist as documents within the PR but the title does not match.

**D4 — PR #124 exists but not in the export**  
PR #124 "Add restricted manual-use pilot results for five private no-tool GPT shells" was CLOSED WITHOUT MERGE and superseded by PR #125. The export sequence jumps 123→125 without acknowledging the closed attempt.

**D5 — backyard-lab-github-mcp-readonly visibility is INTERNAL, not private**  
The repo has `"visibility": "internal"` (visible to all org members) rather than `"private"`. This is an access control fact worth recording.

**D6 — v1-outdoor-planning OpenAI endpoint is /v1/responses, not /v1/chat/completions**  
The live call uses OpenAI's Responses API (`api.openai.com/v1/responses`) rather than Chat Completions. If the export describes the endpoint as chat/completions, that is incorrect.

**D7 — MCP SDK is unverified**  
`MCP_SDK_DEPENDENCY_STATUS = 'unverified'` is a literal code constant. The `@modelcontextprotocol/sdk` package is not confirmed installed. Any export description saying the MCP SDK is "installed" is unverified.

**D8 — No OpenAI SDK (npm package) in any repo**  
Both repos reference OPENAI_API_KEY but neither imports the `openai` npm package. v1-outdoor-planning uses `fetch()` directly. CPDE has no live call at all. If the export says "uses the OpenAI SDK," that is incorrect.

**D9 — Issues #62 and #63 in CPDE are open**  
Two implementation-scope issues ("agent-orchestrated real-photo review prototype" and "internal safety concern screening coordinator agent") are currently open. These represent active work not in the export.

**D10 — PR #120 title does not include ACT record identifiers**  
Export describes as "Draft activation approval records ACT-2026-001 through ACT-2026-005." Actual title: "Draft activation approval records for initial OS operating tracks." The ACT-xxxx identifiers are likely in the PR body/docs, not the title.

---

## 9. CONFIRMED FACTS

Facts from the knowledge export verified as accurate against live state:

- **CF1** — All 5 expected repos exist under Backyard-Lab.
- **CF2** — PRs #119, #121, #122, #123, #125, #126, #127, #128, #129, #130 are confirmed merged.
- **CF3** — PR #55 is merged ("Add OSHA-informed internal safety screening workflow documentation") — 2026-06-05.
- **CF4** — PR #58 is merged — 2026-06-06 (title differs; see D3).
- **CF5** — Issue #52 is closed — "Plan OSHA-informed internal safety screening workflow for ReportReady Photos."
- **CF6** — Construction-Photo-Decision-Engine uses React + Vite + TypeScript.
- **CF7** — SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, SUPABASE_ANON_KEY, SUPABASE_STORAGE_BUCKET are the correct Supabase env var names.
- **CF8** — Storage bucket name is `construction-photo-originals`.
- **CF9** — Supabase migration at `supabase/migrations/20260520_phase3a_foundation.sql` exists.
- **CF10** — CPDE deployed to `https://reportready-photos.vercel.app`.
- **CF11** — CPDE CI runs typecheck, test, and build on Node 22.
- **CF12** — Deterministic routing engine exists in `src/catalog/reportReadyPhotoCatalog.ts` with `getDeterministicRouteFromEffects()`.
- **CF13** — AI observations are inputs to deterministic routing, not the routing authority.
- **CF14** — v1-outdoor-planning uses Expo ~52 / React Native ~0.76.9.
- **CF15** — v1-outdoor-planning has sub-packages: apps/api, packages/contracts, apps/mobile.
- **CF16** — v1-outdoor-planning makes a live OpenAI call in `apps/api/src/openAiDevRuntime.ts`.
- **CF17** — The OpenAI call is backend-mediated; OPENAI_API_KEY is not exposed to mobile.
- **CF18** — v1-outdoor-planning root version is 0.1.4; node >=20.
- **CF19** — MCP scaffold access is scoped to `Backyard-Lab/backyard-lab-os` only.
- **CF20** — MCP scaffold defines 6 tools: get_repository_metadata, get_pull_request_metadata, list_pull_request_files, list_recent_pull_requests, get_file_contents, list_branches.
- **CF21** — MCP scaffold enforces GET-only, read-only operation class, no mutations.
- **CF22** — ANTHROPIC_API_KEY is referenced ZERO times across the entire organization.
- **CF23** — No Anthropic SDK imports anywhere.
- **CF24** — No embeddings, vector stores, fine-tuned models, image generation, or streaming found.
- **CF25** — ClaimStart exists as a private TypeScript domain library for insurance claim preparation.
- **CF26** — ClaimStart is pre-production with manual pilot documentation only; no live API calls.
- **CF27** — MOCK_AI_ENABLED defaults to `'true'` in CPDE, meaning the AI adapter runs in mock mode unless explicitly overridden.
- **CF28** — backyard-lab-os has 0 open PRs and 21 open issues.
- **CF29** — Construction-Photo-Decision-Engine has 3 open issues (all confirmed #62, #63, and one other from PR #67 being open).
- **CF30** — backyard-lab-os description matches: "private founder operating system for moving product ideas through discovery, viability review, prototype handoff, AI-agent implementation, QA/QC..."

---

## 10. CANNOT VERIFY

Items that cannot be confirmed from GitHub alone, or where access restrictions prevented direct verification:

- **CV1** — Full `package.json` dependency lists with exact versions for: Construction-Photo-Decision-Engine (full list), v1-outdoor-planning/apps/api, backyard-lab-github-mcp-readonly. `get_file_contents` is blocked; `search_code` only returns fragments.
- **CV2** — HEAD commit SHA on main for any Backyard-Lab repo (requires git API or `get_file_contents`).
- **CV3** — Full content of `supabase/migrations/20260520_phase3a_foundation.sql` — referenced in docs but not indexed by code search.
- **CV4** — Whether a `vercel.json` exists in CPDE — not returned by `search_code`; may be absent or not indexed.
- **CV5** — Full CI step list for v1-outdoor-planning (typecheck and build confirmed; other steps not verified).
- **CV6** — Full `allowedActions` list in the MCP access profile beyond the first 3 entries visible in a search fragment.
- **CV7** — Content of `.env.example` or `.env.sample` for any repo.
- **CV8** — package-lock.json version reconciliation for v1-outdoor-planning (to check for true mismatches).
- **CV9** — Whether `@supabase/supabase-js` npm package is present in CPDE package.json (search returned no hit; may be present but not indexed in the fragment).
- **CV10** — Full issue list for v1-outdoor-planning (26 issues per metadata, but issue search was scoped to CPDE in available results).
- **CV11** — All PRs in backyard-lab-os below #86 (the search returned the 50 most recent; ~37 earlier PRs exist but were not retrieved).
- **CV12** — Content of ClaimStart's `src/rules.ts` beyond the import list visible in the fragment.
- **CV13** — Whether `OPENAI_API_KEY` is actually set in the Vercel production environment for either deployed service.
- **CV14** — Whether `MOCK_AI_ENABLED` is explicitly set to `false` in the Vercel CPDE deployment (i.e., whether live mode is actually active in production).
- **CV15** — PR #58 PR body content — to confirm whether evidence log template and activation-readiness checklist are present as described in the export.
