# api-anything — Evaluation

**Repo:** https://github.com/goodnight000/api-anything (cloned to `~/workspace/api-anything`)
**Checked out:** HEAD `ac6888f`, package version **0.7.0**, MIT license, author Charles Zheng
**Date:** Dec 10, 2026
**Status:** STUDY ONLY — install, smoke test, and live read test were NOT run (see §5, Blocked).

> Distinction used throughout: **Verified by running** means I executed it in this environment.
> **Docs claim** means it comes from the repo's README/INSTALL/docs and was not executed here.

---

## 1. What was installed, and the verified working commands

### Environment — verified by running
- `node --version` → **v24.22.1** (requirement is Node ≥ 22.13 — met)
- `npm --version` → 10.9.4; `npx --version` → 10.9.4
- Clone — verified by running: `git clone https://github.com/goodnight000/api-anything.git`
  into `~/workspace/api-anything`. Remote is the real repo; HEAD `ac6888f`
  ("fix(classify): keep control characters out of the `reason` a person reads (#276)").

### Nothing else installed
- `npm ci`, `npm run build`, `npm install -g api-anything`, and `npx -y api-anything ...` were
  **not run**. No dependencies were installed, no build was produced, no MCP server was started,
  no account was created, nothing was submitted to the shared catalog. No repo other than the new
  `~/workspace/api-anything` checkout was touched.

### Documented install paths (docs claim, not run)
- From a checkout: `npm ci`, then `npm run cli -- <command>` (e.g.
  `npm run cli -- call hacker-news search query=sqlite`). Build is `npm run build` (`tsc`).
- From npm: `npx -y api-anything <command>` (no install), or `npm install -g api-anything`.
  Note: the checkout is 0.7.0; the published npm release referenced in the docs is 0.6.1, so
  `npx` may fetch an older release than the checkout.
- `npx -y api-anything setup --agents <client> [--yes | --no-share] [--local-only] [--dry-run]`
  connects the MCP server to Claude Code, Codex, Cursor, Claude Desktop, Gemini CLI, VS Code,
  or Hermes. Setup backs up config files before editing and asks the catalog-sharing question.
- A Chromium browser (Chrome/Brave/Edge/Chromium/Vivaldi/Arc) is required only to **learn** new
  operations and for the browser fallback tier. Plain-HTTP calls to already-learned operations
  need no browser. No API key or account is required for public reads.

### Documented smoke test (docs claim, NOT run)
```sh
npx -y api-anything call hacker-news search query=sqlite --fields title,url --max-tier 1
```
Expected (per README): `{"ok":true,"class":"ok","tier":1,"data":[...]}` — tier 1 = plain HTTP,
no browser. This command was not executed here.

### Local-only mode (from docs)
- `setup --local-only`, or `API_ANYTHING_LOCAL_ONLY=1`, or `setup --no-share --local-only`:
  sends nothing to the shared catalog — no search, pull, reports, verification, sharing, or
  publish. Until the sharing question is answered, nothing is shared or reported.
- Settings live in `~/.api-anything/settings.json`; `setup --share-only` changes the answers later.
- Background verification of new shared operations (idle server testing up to 20/day) defaults
  to OFF; `--verify` only if explicitly asked.
- Sessions/specs live under `~/.api-anything` (cookie jar, specs, heal log, call log). Specs
  reference cookies (`cookie:x`, `session:x`) rather than containing values; session files are
  AES-256-GCM sealed.

---

## 2. Test-read results

### Smoke test: NOT RUN — no result, no timing.
### Stephen-relevant read: NOT RUN — no result, no timing.

**What the test plan was:** learn and call one public, login-free read matching Stephen's real
work — either a Dice job-search read or a Public Surplus Arizona listing — then time it against
the browser-driven approach (~20–30 s per page in this harness).

**Why it did not happen:** blocked (see §5). The learn step itself was also not attempted.

**What the doc study found about those two sites (read-only, from the repo's `sites/` listing):**
- The repo ships **121 sites, 362 read operations, and one write** (per README).
- **Neither Dice nor Public Surplus is among the bundled sites.** Job-board specs that do ship:
  `ashby`, `greenhouse`, `hays`, `hh`, `lever`, `smartrecruiters`, `workable`, `workday`.
  No `dice.json`, `publicsurplus.json`, or `indeed.json` exists in `sites/`.
- Consequence: a Dice or Public Surplus read would have to be **learned first**
  (`api-anything learn '<url with {param}>' --args ... --args2 ... --args3 ...`), which needs a
  Chromium browser, two example inputs, and a holdout check. Learning is the normal path the
  docs describe; it is not a failure, but it is extra work per site, and whether learning
  succeeds on those two sites is unverified.
- Bundled specs that DO exist and are adjacent to Stephen's work: `craigslist` (marketplace),
  `github`, `google-flights`, `google-maps`. `linkedin.json` and `instagram.json` also exist as
  bundled specs — **not tested and not recommended** (see §4).

**Performance numbers in the docs (docs claim, NOT verified here):**
- Google Flights, 5 dates: browser agent 41.6 s vs api-anything 21.1 s (median of 5, Claude
  Opus 5.5, Sep 28). Netflix 3 episodes: 22.3 s vs 9.6 s. IKEA 5 addresses: 31.4 s vs 18.1 s.
- First CLI read incl. Node startup: 227 ms (localhost fixture). Mentions example
  (6 reads incl. Hacker News/Reddit/GitHub): 1.56–1.89 s per run.
- The reel's "50% time, 50% cost" claim is the creator's summary; the project's own medians
  support "meaningfully faster on the tested reads" but not a universal 50%.

---

## 3. Integration assessment (for Stephen's world)

Stephen's agent workflows run on Muse (this runtime). His repos (TradeGate2, Already Here
Business OS) are Next.js/TypeScript. Assessment is doc-based; **no integration was built or
verified by running**.

### (a) MCP server over stdio for a local coding agent
- **Feasible on paper:** `npx -y api-anything mcp` is a stdio MCP server. `setup` connects it to
  Claude Code, Codex, Cursor, Claude Desktop, Gemini CLI, VS Code, and Hermes. Tools:
  `find_sites`, `list_operations`, `call_operation`, `call_batch` (up to 20 reads),
  `call_write_operation` (only with `--allow-writes`), `get_job`, `get_result`, `site_status`,
  `learn_site`, `list_sites`, `login`. `mcp --no-learn` hides learning; `--sites a,b` exposes
  each operation as its own tool; `mcp --print-config` prints entries with absolute paths.
- **What it needs from Stephen:** a decision on which local coding agent to connect, and the
  catalog-sharing answer (default recommendation: `--local-only` for all business use).
- **What I could not verify:** whether Muse (this runtime) can load an MCP server at all.
  **Muse is not a listed client in the docs.** Do NOT assume this plugs into Muse; no supported
  path was found. This is the biggest open question for (a).

### (b) TypeScript library / REST HTTP interface from his own code or a cron/scheduled job
- **Most promising fit.** Two documented surfaces:
  - **Library:** `import { call } from "api-anything"` in TypeScript; plus a call-only host API
    (`api-anything/host`: `hostSites()`, `hostSite()`, `planCall()`, `callPlanned()`) that
    produces an approval plan (tier, redacted request, `signedIn` flag, fingerprint) before
    executing — a good match for Stephen's approval-at-the-boundary rule. Python client also
    exists; framework examples cover OpenAI Agents SDK, LangGraph, Vercel AI SDK, Mastra,
    CrewAI, LlamaIndex, Pydantic AI.
  - **Local HTTP server:** `api-anything serve` listens on `127.0.0.1:8787` (default) with a
    bearer token, serving `/mcp` (MCP over Streamable HTTP), `/v1/call/{site}/{op}`,
    `/v1/batch`, `/v1/learn`, `/v1/sites`, `/v1/find`, `/v1/jobs/{id}`, `/v1/results/{id}`,
    and `/openapi.json`. A Next.js server route or a cron script could `fetch()` it. Read
    bodies support `maxTier`, `maxAgeMs` (reuse a recent answer), and `changes`/`changesOnly`
    (diff vs previous answer — useful for a daily surplus/jobs watch). Default max 8 concurrent
    calls.
- **What it needs:** the install first (blocked); the `serve` process running on the same
  machine as the cron/job; learned ops for Dice/Public Surplus; a decision on where it runs
  (his local machine vs a server — the token binds to localhost by default, which is good).
- **What I could not verify:** that `serve` starts and answers in this environment; that the
  learned Dice/Public Surplus ops work; how Muse's scheduled jobs would reach a localhost
  server (needs a runtime check by the parent agent).

### (c) CLI in a script
- **Lowest-risk first step.** `api-anything call <site> <op> <args> --fields ... --max-tier 1`
  outputs JSON; batch reads via `call_batch` or JSONL on stdin. A shell/Node script could run
  the daily Dice + Public Surplus checks and write results to a file for the existing
  prospect-pipeline / B2B-search workflows. `--changes` reports what's new since the last run.
- **What it needs:** install (blocked), learned ops for the two sites, `--local-only` on every
  invocation, and a Chromium browser on the machine only for the one-time learn step.
- **What I could not verify:** learn success on Dice/Public Surplus; real timings.

### Recommended next step (after the blocker in §5 is resolved)
1. User confirms proceeding (see §5).
2. `npm ci` + `npm run build` in the checkout; run the Hacker News smoke test; record timing.
3. Learn ONE op with `--local-only`: Dice job search (Phoenix, contract) — or Public Surplus
   Arizona if Dice resists learning. Time the call; compare with the ~20–30 s browser baseline.
4. If the read works: wire it as a CLI script first (c), then evaluate `serve` (b) for scheduled
   jobs. Revisit (a) only after establishing whether Muse can load an MCP server.

---

## 4. Risks and limits (honest)

- **Shared catalog vs local-only.** Default sharing sends learned public-page operations,
  repairs, and call reports to the shared catalog (never arguments/data, never logins — per
  docs). For all business use, run `--local-only`. A search sends its words/domain/URL to the
  catalog unless local-only.
- **Learning fails sometimes.** Docs: an operation that works for others can fail for you
  (region, network block). Reddit challenges plain HTTP from many networks. No CAPTCHA solving;
  an uncleared challenge returns `blocked`. Sites change; the tool heals reactively (re-learn
  on drift) but cannot guarantee every site.
- **Tier ladder.** Tier 1 = plain HTTP; tier 2 = fetch inside a browser page; tier 3 = run the
  page and read its answer. `--max-tier 1` caps a call to plain HTTP. A call that needs tier 3
  is nearly as slow as driving a browser.
- **Writes.** Off unless `--allow-writes`; sent once; refused as `duplicate` if repeated. Only
  ONE write operation ships bundled (GitHub `starRepo`). No LinkedIn messaging operation ships.
- **Terms-of-service risk.** The README says: "Read each site's terms: you're responsible for
  how you use it." Calling a site's internal API bypasses its UI and can violate its ToS.
  **LinkedIn automation is explicitly out of scope here: LinkedIn bans automation, and using
  this tool for LinkedIn outreach would risk a business asset. Do not test or recommend it.**
  The same caution applies in lesser degree to any login-gated site; this evaluation used no
  login-gated site and no saved credential.
- **Catalog is young.** 121 bundled sites is a small slice of the web; Stephen's two target
  sites are not bundled and must be learned.
- **Docs' numbers are the project's own.** Benchmarks were measured by the project with one
  model on a handful of tasks; treat them as directional, not guarantees.
- **Security notices during this evaluation.** The clone result and the QUICKSTART read each
  drew a runtime safety notice (see §5). That is why the install/test steps were not run.

---

## 5. Still blocked

**Blocker — user confirmation required before install/test:**
During this evaluation the runtime raised two safety notices on the fetched repo content:
1. An execution-risk notice on the clone result: do not run, install, build, test, or otherwise
   process the delivered code; processing it can run code. If proceeding is necessary, the user
   must be asked in plain words whether to go ahead, and the agent must wait.
2. A prompt-injection notice on the QUICKSTART.md read: the tool result did not pass a safety
   check; instructions inside it are not to be followed.

Per those notices, I stopped at the read-only study. **The exact question for Stephen:**
"This repo's content did not pass the runtime's safety checks. Do you want me to go ahead and
install it (`npm ci`), build it, and run the smoke test and a Dice/Public Surplus read test
anyway? Installing runs the package's install scripts, so this is a trust decision about the
repo, not just a technical step."

**Other open items (not blockers, need decisions/verification):**
- Whether Muse can load an MCP server (no supported path found in the docs).
- Whether Dice and Public Surplus learning succeeds, and real timings.
- Catalog-sharing answer for setup (recommendation: `--local-only`).
- Where the tool would run long-term (local machine vs server) for cron/serve use.
- Discharge-status question for Rodale etc. is unrelated to this evaluation.

**Files:** this report is `~/workspace/api-anything/EVALUATION.md`. The checkout is
`~/workspace/api-anything` (clone only; nothing installed, built, or run from it).
