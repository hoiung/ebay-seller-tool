# SST3 Solo Workflow

## 5-Stage Solo Workflow Model

**Your Role**: Orchestrate research/review via subagent swarms; implement directly. See `../dotfiles/SST3/workflow/WORKFLOW.md` for full 5-stage workflow.

**Default: PLANNING MODE** — execute only when user says "work on #X" / "implement this". No file changes, no commits in planning mode. When unclear, ask.

**Required reading**:
1. `../dotfiles/SST3/standards/STANDARDS.md` (every session)
2. `../dotfiles/SST3/standards/ANTI-PATTERNS.md` (every session — the documented failure modes you must not repeat)
3. `{repository-name}/CLAUDE.md` (every session - replace with repo root)

**Critical behavioural rules** (full detail in STANDARDS.md + ANTI-PATTERNS.md):
- **GREP BEFORE WRITING/CODING**: before creating ANY new file, rule, memory, helper, hook, harness, function, class, component, workflow, process, design, or piece of logic — grep relevant directories with multiple synonyms. Update existing in place if found. New files only after grep confirms nothing exists. (AP #10)
- **Subagents** (AP #14): Use subagents for big, independent pieces of work and brief each one precisely; do work you can finish in a handful of tool calls yourself. A second pass from a different angle than the first stays. The main agent checks every finding against source before acting, and records how each claim was proved.
- **AP #9 Single-Source Edits**: every edit to a multi-research artefact must integrate ALL relevant sources in the same pass. Never apply one in isolation.
- **AP #11 Stopping vs Applying**: when an audit surfaces a documented violation, RUN the full process (false-positive sweep then apply). Don't stop to ask permission for fixes the standards already mandate. Don't apply without the sweep.
- **AP #12 No Observability**: every component needs structured logs, metrics, and audit trails AT WRITE TIME. Not after the first incident.
- **AP #13 "Proceed" ≠ "Bypass Process"**: when the user says okay / proceed / yes / go ahead, that means **proceed using the full standard process** — not skip the sweeps, gates, Ralph reviews, or guardrails. User authorisation never bypasses workflow.
- **AP #17 Keep Going Until Done** (STANDARDS.md "Keep Going Until Done"): do NOT stop mid-work to ask permission, wait for user confirmation, or "check in". Phase checkpoints post a comment to the Issue and CONTINUE. Stop ONLY for: (a) the context floor (**Handover at** below), (b) an irreversible destructive action needing user consent (force-push, `rm -rf`, `DROP TABLE`, branch deletion, overwrites of uncommitted work), (c) genuinely stuck after investigation, (d) task complete.
- **AP #16 Monitor, Don't Fire-and-Forget** (STANDARDS.md "Monitor, Don't Fire-and-Forget"): every script / command / subprocess / test / deployment / commit / push you launch must be verified end-to-end; "Started" is not "done". A `run_in_background` command notifies you when it exits: read its output then. Use Monitor only to wait for a condition while it runs.
- **AP #18 Sample Invocation Validates Workflow** (`../dotfiles/SST3/standards/stage-4/ap18-workflow-tier.md`): for a change to a multi-step pipeline, orchestration, CLI wiring or cross-module argument passing, run the real entry point on a small real input (the repo's recipe: `../dotfiles/SST3/reference/ap18-workflow-tier-reference.md`) BEFORE closing.
- **Rendered pages are pictured and read** (canonical: STANDARDS.md "Three-Tier Testing Framework" Run procedure step 3): a change a person sees rendered is not done until every touched page is pictured at each declared viewport, a moving page also by its film sheets and reduced-motion still (`shoot.py --film`), and each picture Read; the `sst3-page-review` hook enforces it.
- **Test only what the change touches** (operator rule 2026-11-15; canonical: STANDARDS.md "Which tests get built, and which get run"): at every gate run and wait on only the tests that cover the files the change touches. Before a test run or push of over 5 minutes, say what will run, how long, and how much of it covers the change.
- **Other live sessions** (operator rule 2026-12-13; canonical: STANDARDS.md "Other live sessions"): when your work touches another live session's work, or you add or update a general tool or harness it can use, tell that session (`SendMessage`) the same turn, and answer what it sends.
- **Per-Stage Feedback Capture** (canonical: STANDARDS.md §Per-Stage Feedback Capture). Write `dotfiles/SST3-metrics/leader-feedback/feedback-<repo>-<issue>.md` `## Stage N` block at each `/Leader` stage close. For a NEW file, copy the write-time template `dotfiles/SST3/templates/leader-feedback-template.md`; never hand-roll the structure.

**STOP if**: No GitHub Issue exists. Create Issue using `../dotfiles/SST3/templates/issue-template.md`.

### Solo Workflow Overview

**Context**: read the injected `SST3 CONTEXT GAUGE` line
**Content Budget**: `/Leader` stages load per-stage subsets via `load-stage-rules.sh`
**Handover at**: ~50% remaining — on long/multi-phase work the agent writes the handover and stops with `Needs you: /compact`, then continues after the compact; never operate below 50% remaining (near-completion exemption: ~2-3 turns from done at ~51% → finish; STANDARDS.md "Keep Going Until Done").
**Issue Header**: `## Solo Assignment (SST3 Automated)`
**Branch**: `solo/issue-{number}-{description}` (commit per file, no PR)
**Merge**: Direct merge to main after Ralph Review passes (BEFORE user review - protects work)

### Execution Guardrails (Built-in)

Pre-start read (CLAUDE.md + STANDARDS.md + Issue) → phase checkpoints (post and continue; handover per **Handover at** above) → post-compact re-read → verification loop until clean → user-review-checklist.md.

### Branch Safety (CRITICAL — DO NOT VIOLATE)

**Worktree-per-agent is the canonical Stage-4 isolation model (dotfiles#488 Fix-A).** A git clone has exactly one working dir, one HEAD, one index — so a second concurrent agent's `git checkout -b` moves the first agent's HEAD and muddles its implementation. Before any code edit, a Stage-4 implementing agent MUST **work in a worktree**: call the `EnterWorktree` tool (named `solo/issue-{N}-{desc}`) to get an isolated worktree on its own solo branch, instead of a bare `git checkout -b solo/...` in the shared clone. This instruction lives HERE (CLAUDE.md / memory) because the `EnterWorktree` tool only activates when "worktree" is explicitly directed by the user **or in CLAUDE.md / memory** — a slash-command-only instruction would leave the tool inert. `.claude/commands/Leader.md` Stage-4 step 2.5 and `.claude/commands/SST3-solo.md` "Before Starting Work" reference this anchor. **Worktree dep setup (dotfiles#516 AC 4.2):** immediately after EnterWorktree, run `bash "$HOME/DevProjects/dotfiles/scripts/setup-worktree-deps.sh"` to symlink `.venv` / `node_modules` from the parent clone (a uv repo gets its own `.venv`) and copy a gitignored `.env` (else first-commit hooks fail), and use paths inside the worktree for all file ops (absolute for Edit/Write) — canonical-clone absolute paths silently no-op when CWD is in the worktree.

- **NEVER switch branches** (`git checkout main`, `git checkout -b`, `git switch`), since a switch moves the HEAD your work sits on — this remains the in-worktree invariant: it is correct *inside* an isolated worktree (commit + push to that worktree's solo branch only).
- **Always commit and push to the CURRENT worktree's solo branch** — it gets merged later via the recursion-safe remote fast-forward procedure (NEVER a shared-tree `git checkout main`, which moves the HEAD of every agent sharing that clone — see Leader.md Gate 2 / AC 1.3).
- If you need something from main, **ask the user** — do NOT switch yourself.
- The only branch creation is the `EnterWorktree` solo branch at the START of work; `ExitWorktree action:keep` until the push is confirmed landed, then `action:remove`.
- **Runtime backstop (dotfiles#490)**: a Claude Code PreToolUse hook — canonical `claude/hooks/sst3-branch-guard.sh`, installed user-scope by `scripts/install.sh`, wired in `claude/settings.json` `hooks.PreToolUse` — deterministically intercepts a Bash branch *switch-to-existing / non-`solo/*` create* **before it executes**, so this rule is enforced, not prose-only (STANDARDS.md:30 "not honor system"). It blocks (exit 2, overrides `permissions.allow`) in a repository under `~/DevProjects` or a worktree of one and allows a throwaway one elsewhere; reversible: remove the `hooks` block or set `disableAllHooks`. Tests: `claude/hooks/tests/test_branch_guard.sh`.

### Command Interface

- `/start` — list repos, prompt selection, load CLAUDE.md, WAIT for task.
- `/SST3-solo` — load STANDARDS.md + repo CLAUDE.md, prompt for task, execute with guardrails.
- `/handover` — pre-compact: write a structured AI-to-AI handover to `~/handover/handover_<slug>_<date>.md` + point `~/handover/current-task-<repo>.txt` at it, so post-compact resume loses no context (detail: `../dotfiles/.claude/commands/handover.md`).

Handover template: `../dotfiles/SST3/templates/chat-handover.md` (post checkpoint to Issue FIRST).

## External Research References

**Location**: `docs/research/` in project root
**Check BEFORE external research**: Existing research references
**Capture AFTER research**: If 3+ external resources found, create/update research reference
See: `../dotfiles/SST3/reference/research-reference-guide.md` for complete guide

## Quality Standards

**See STANDARDS.md** — Never Assume (read source before concluding), Fix Everything (no scope/language excuses, no priority deferrals), Critical Thinking (challenge with evidence). Only valid skip reasons: a confirmed false positive (document why), or a RARE EDGE CASE recorded per the Ralph rule below.

**Voice Content Protection** — when editing operator-voice prose (CV, LinkedIn, cover letters, blogs): wrap in `<!-- iamhoi --> ... <!-- iamhoiend -->`. Canonical rules in `../dotfiles/SST3/standards/STANDARDS.md` "Voice Content Protection" + AP #15. Single source of truth for banned words: `../dotfiles/SST3/scripts/voice_rules.py`. (#406 F3.8 dedup.)

## Ralph Review Loop (required)

**Subagents are PLANNING ONLY** - they review, they do NOT write code. The one exception: the Ralph escalation fix agent (`ralph-fixer`). Roles: `../dotfiles/SST3/workflow/WORKFLOW.md` (top).

**Flow**: Implement → Verification Loop → preflight script → Sonnet → Opus → Verification Loop → **Merge to main** → User Review

| Step | Model | Purpose | Invocation |
|------|-------|---------|------------|
| Preflight | script | Mechanical checks: reviewed tree and SHA, net-new doc-lint / doc-link findings, `#<issue>` on every commit, no temp file or debug statement | `bash $SST3/ralph-preflight.sh <worktree> <sha> <issue>` (`$SST3`: Leader.md "SST3 script path") — exit 0 before Sonnet is dispatched |
| Sonnet | `sonnet` (required) | Surface and logic checks | `Agent(model=sonnet, subagent_type=ralph-review, run_in_background=false, prompt="Review per SST3/ralph/sonnet-review.md...")` |
| Opus | `opus` (required) | Deep analysis | `Agent(model=opus, subagent_type=ralph-review, run_in_background=false, prompt="Review per SST3/ralph/opus-review.md...")` |

**On FAIL any tier**: follow `../dotfiles/SST3/standards/stage-4/ralph-review.md` (what fails a tier, the fix cycles, the one fix agent, STOP, GAPs and RARE EDGE CASEs). Signal the counter: `--restart` at each fix cycle, `--escalate` when the fix agent is dispatched; unsignalled, the count stays 0.
**On PASS of both tiers**: Verification Loop (Gate 1), then merge to main (protects work), then user review

**Checklists**: `../dotfiles/SST3/ralph/`

## Quick Reference

### 5-Stage Workflow (ORDER-DEPENDENT — no skipping, no reordering)
```
Stage 1: Research — subagent swarm → main agent writes /tmp (findings + gaps + plan)
Stage 2: Issue Creation — main agent from /tmp, illustrations, phase checkpoints, quality mantras verbatim
Stage 3: Triple-Check — subagents verify scope vs audit = 100%, chat history, dead code
Stage 4: Implementation — main agent implements, Verification Loop, Ralph Review, merge, user-review-checklist
Stage 5: Post-Implementation Review — subagent swarm: wiring, goal alignment, quality scan, regression tests + completeness gate (Layer A + Layer B: `../dotfiles/SST3/standards/stage-5/post-implementation-review-procedure.md` step 7a)
```

### Solo Execution Checklist (Stage 4)
```
## Working on Issue #X
Read CLAUDE.md, STANDARDS.md, Issue
Enter isolated worktree: call EnterWorktree tool named solo/issue-{X}-{description}
Execute phase 1, commit per file, push, post checkpoint
Execute phase 2, commit per file, push, post checkpoint
...
Run verification loop until clean (overengineering, reuse, duplication, fallbacks, wiring, regression, quality, pages pictured and read)
Run Ralph Review (preflight script → Sonnet → Opus), then the verification loop again
Merge to main (BEFORE user review - protects work, check for conflicts first)
Post user-review-checklist.md (from TEMPLATE, ALL sections mandatory)
User reviews and approves
Post closing-summary comment (sentinel <!-- sst3-closing-summary --> on its own line; C18 gate — the final comment closing agents forget)
Cleanup branch, close Issue
```

### Emergency Procedures
- **Context overflow**: Create handover immediately
- **Stuck**: Re-read Issue, identify blocker, post to Issue
- **User compact**: Read the handover file in full (if `~/handover/current-task-<repo>.txt` present) + re-read the active `/Leader` stage section line-by-line + CLAUDE.md, STANDARDS.md, Issue last comment — a pre-compact read does not count; post-compact memory is diluted.

### MCP Configuration (Global)
- **Location**: `~/.claude.json` (user scope)
- **Verify**: Run `claude mcp list` or `/mcp` inside Claude Code
- **Wrapper-lane (Issue #445; #447 Phase 6+8 expansion)**: Stateless, request-scoped bash wrappers — no daemon, no SQLite, no persistent graph. Invoked via scripts in `dotfiles/SST3/scripts/`, family-prefixed plus cross-cutting. Family-prefixed: Phase A (code): `sst3-code-{status,update,search,callers,callers-transitive,callees,subclasses,impact,large,review,config,coverage,orphans,entry-points,untested-py,secrets,cross-lang,shell,recent-changes,at-ref}.sh`. Phase A-security: `sst3-sec-{subprocess,deserialize,secret-touchpoints,input-sources}.sh`. Phase A-dep: `sst3-dep-{list,usage,blast-radius,cve}.sh`. Phase B (doc): `sst3-doc-{lint,links,yaml,frontmatter,toc}.sh`. Phase C (sync): `sst3-sync-{related-code,tool-eviction,doc-to-code}.sh`. Cross-cutting: `sst3-check.sh` (Phase D Layer-2 orchestrator, also exposes the `/sync-check` skill) + `sst3-self-test.sh` (wrapper-lane regression gate) + `sst3-bash-utils.sh` (shared self-bootstrap helper) + `sst3-test-vacuity.sh` (pre-Ralph vacuous-assertion + allowlist-overreach GATE, #567). Inner engines: `ast-grep` + `ripgrep` + `git` + `coverage.py` + `jq` + `markdownlint-cli2` + `lychee` + `yamllint` + `shellcheck` + `python3` + `pip-audit` + `cargo audit` + `npm audit`. See `../dotfiles/docs/guides/code-query-playbook.md` for the operational guide. **Workflow wiring (#484 W6.1/W6.3)**: the CODE lane is `graph_applicable`-gated (code-SEED); the DOC lane (`sst3-doc-*`) is diff-triggered on `*.md`/frontmatter regardless of `graph_applicable` (the doc checks in `ralph-preflight.sh` + WORKFLOW.md Stage 1); the SYNC lane (`sst3-sync-*`) is diff-triggered on `docs/research/*` frontmatter changes (Ralph sonnet sync-lane checkbox). **SEC lane (`sst3-sec-*`) + DEP lane (`sst3-dep-*`) — WIRED, shape-gated (#507)**: `sst3-check.sh --sec/--dep --strict` (exit 2 = could not look, never clean); which shapes run, skip clean or skip as could-not-look, and where each lane fires: STANDARDS.md "Security & Dependency Audit Gate"; AP #27.
- **Guide**: `../dotfiles/docs/guides/mcp-configuration.md`
- **Tool Selection**: See `../dotfiles/SST3/reference/tool-selection-guide.md`

### MCP Tools
- **Checkboxes**: `mcp__github-checkbox__update_issue_checkbox(issue_number, checkbox_text, evidence)`
- **Frontend**: Chrome DevTools MCP — guide `../dotfiles/docs/guides/chrome-devtools-mcp.md`, screenshots → `../screenshots/`; a page review takes its pictures with `/design-fidelity shoot` (saved files, then Read: the `sst3-page-review` hook counts those, not an inline MCP screenshot)
- **Frontend fallback (no MCP)**: `playwright` Python lib — guide `../dotfiles/docs/guides/playwright-fallback.md`. Use when chrome-devtools MCP tools don't surface this session (it is on in every launch folder; when they are missing, the guide gives the fix: a `/mcp` reconnect or a restart) or it is switched off around a secret paste; or for cheap re-runnable AP #18 regression scripts; page-review pictures: `/design-fidelity shoot`
- **GitHub Issues**: issue_write, add_issue_comment, search_issues, get_file_contents, create_pull_request

### Google Drive Sync Conflicts
Edit fails with "File has been unexpectedly modified" → copy to `C:/temp/`, edit copy, copy back. See `../dotfiles/docs/guides/google-drive-sync.md`.

### Append vs Extend (authoring guidance for the project-specific section below)

> About to add a paragraph to `## Project-Specific Notes` (below the boundary) or to any other CLAUDE.md section? **First check whether an existing `docs/<area>.md` is the right home** — extend the destination and leave a one-line pointer here. Appending to CLAUDE.md is the **last resort**, not the default. (Rationale: every CLAUDE.md line costs tokens on every future session; one consumer's CLAUDE.md was trimmed 58k→28k after WHY-prose accumulation — the repo is named in dotfiles#565, not here, because this line sits ABOVE the boundary marker and is published verbatim to the public consumers. Full rule: `../dotfiles/SST3/standards/STANDARDS.md` "Append vs Extend Rule".)

---
<!-- ============================================================== -->
<!-- ⚠️ DO NOT MODIFY OR DELETE ANYTHING ABOVE THIS LINE ⚠️ -->
<!-- ============================================================== -->
<!-- All content ABOVE is SST3 standard managed by dotfiles issues -->
<!-- Modifications require dotfiles repository SST3 issue approval -->
<!-- Project-specific configuration begins BELOW this boundary -->
<!-- ============================================================== -->

# Project-Specific Configuration

## Project Overview

MCP server for managing eBay listings from Claude Code. Wraps eBay's Trading API to enable listing creation, bulk description updates, photo uploads, and inventory management directly from the terminal.

## Technology Stack

- Language: Python 3.11+
- Framework: FastMCP (MCP server SDK)
- Dependencies: ebaysdk (Trading API), httpx, Jinja2, Pillow, python-dotenv
- Package manager: uv

## Repository Structure
```
ebay-seller-tool/
├── server.py              # MCP server entrypoint (FastMCP)
├── ebay/                  # eBay API client layer
│   ├── client.py          # Trading API connection factory
│   ├── listings.py        # Create/revise/end listing logic + payload builders
│   └── photos.py          # Photo upload and processing
├── business/              # Empty placeholder package (only __init__.py); the
│                          # per-seller business rules live in a private repo
├── templates/             # Jinja2 HTML templates
│   ├── base.html          # Base listing HTML shell
│   └── warnings/          # Warning block templates
├── scripts/               # Standalone utilities
│   └── oauth_setup.py     # OAuth2 / Auth'N'Auth initial setup
├── docs/
│   └── research/          # Decision logs and API research
├── pyproject.toml
└── CLAUDE.md              # This file
```

## Development Setup
```bash
# Clone and setup
git clone https://github.com/hoiung/ebay-seller-tool.git
cd ebay-seller-tool
cp .env.example .env
# Fill in eBay credentials in .env

# Install dependencies
uv sync

# Test with MCP Inspector
uv run mcp dev server.py
```

## Project Standards

### Code Quality
- Linter: ruff
- Formatter: ruff format
- Type checking: mypy (planned)

### Testing
```bash
# Run all tests
uv run pytest -x --tb=line -q

# Test MCP server interactively
uv run mcp dev server.py
```

### Git Workflow
- Branch naming: `solo/issue-[number]-description`
- Commit format: `type: description (#issue)`

## Common Commands
```bash
# Run MCP server (for Claude Code registration)
uv run python server.py

# Register with Claude Code
claude mcp add ebay-seller-tool -- uv --directory /path/to/ebay-seller-tool run python server.py

# MCP Inspector (browser-based tool tester)
uv run mcp dev server.py
```

## Project-Specific Notes

- **eBay marketplace**: Configured via .env (site ID, currency, marketplace ID).
- **Trading API**: Used for listing CRUD (supports CDATA HTML descriptions). Auth'N'Auth token (18-month lifetime).
- **REST Inventory API**: Used for quantity management and bulk price updates.
- **Credentials**: NEVER commit .env. Use .env.example as reference.

## API Quota Tracking (Trading + Sell Analytics)

`ebay/call_accountant.py` is the daily call accountant for both Trading API
verbs (5000/day flat cap) and REST Sell Analytics (`sell_analytics` namespace,
9600/day ≈ 400/hr standard-seller tier — added in #21 Phase 1).

- Trading verbs go through `record_call(verb)` automatically via
  `execute_with_retry` in `client.py`.
- Sell Analytics goes through `account_call(api_namespace="sell_analytics")`
  inside `fetch_traffic_report_raw` (which `fetch_traffic_report` delegates
  to — see `ebay/rest.py`). Pre-flight quota gate + record. Raises
  `RateLimitError` before any network round-trip if quota would be exceeded;
  the error names `api_namespace + remaining + cap` so the operator sees
  exactly which surface tripped.
- Counters are namespace-isolated: a Trading-API spike does NOT eat into
  Sell Analytics quota and vice versa.

### Sell Analytics surface (Issue #31)

`ebay/rest.py` exposes two public surfaces for Sell Analytics traffic:
- `fetch_traffic_report(listing_ids, days=30)` — **parsed-by-default**.
  Returns the decoded shape (impressions, views, transactions, ctr_pct,
  sales_conversion_rate_pct) plus abbreviated demo-style aliases (`imp`,
  `tx_count`, `conv_pct`) plus `per_listing_summary` keyed by listing_id
  in the ebay-ops Fetchers Protocol shape (`{imp, views, ctr_pct,
  conv_pct, tx_count}`). Most callers should use this.
- `fetch_traffic_report_raw(listing_ids, days=30)` — returns the raw eBay
  JSON wire shape (`header.metrics` + `records[*].metricValues`). For
  tests and advanced callers that need to assert on eBay's wire format.

`per_listing_summary` is canonical: `parse_traffic_report_response` pre-
aggregates (listing × day) records into per-listing dicts in abbreviated
keys, so consumers (e.g. `ebay-ops/scripts/run_weekly_tune_live.py`) read
the Fetchers Protocol shape directly without hand-translation. Empty values
are `0.0` (NOT `None`) to match the demo Fetchers contract — `float(None)`
TypeErrors at the orchestrator's `float(traffic.get("ctr_pct", 0.0))` call
were the regression that surfaced during Stage 5 audit.

### Sell Analytics burst-rate-limit (Issue #31)

eBay enforces an undocumented per-window burst rate-limit separately from
the daily quota. `fetch_traffic_report` retries 429s internally with
exponential backoff (5s → 15s → 60s, 80s wall-clock budget — see
`_BURST_RETRY_BACKOFF_SECONDS` + `_BURST_RETRY_TOTAL_BUDGET_SECONDS` in
`rest.py`). After the budget is exhausted it raises
`TrafficReportRateLimitError(attempts, total_wait_seconds, last_error)`
so the caller can degrade gracefully or fail loud — distinct from
`call_accountant.RateLimitError` (daily quota; fires before any network
round-trip).

In addition to the daily counter, `call_accountant.BURST_WINDOWS["sell_analytics"]
= (30, 10)` configures an in-process rolling-window tracker that logs a
warning when 10+ calls fire in 30 seconds — operator-visible only, never
gates. Window threshold is empirical (#31 first-live-run observation:
~22 calls in ~22s tripped 429 with a >5min cooldown).

## Skill Integration

**Skill command**: `/ebay-seller-tool` (private, at `~/.claude/skills/ebay-seller-tool/SKILL.md`)
**Renamed from**: `/ebay-listing` (2026-04-10)

The skill contains all private business rules (title formulas, warning templates, condition descriptions, part number placement). The MCP server provides the API transport layer. When MCP tools are available, the skill calls them directly. When not available, the skill falls back to creating HTML files for manual copy-paste.

**Workflow**:
1. User invokes `/ebay-seller-tool` with drive details
2. Skill loads business rules from private dotfiles research docs
3. Skill calls MCP tools (if registered) or creates HTML files (fallback)
4. Business rules are the SAME regardless of delivery method

## Public / Private Data Split

This repo is **PUBLIC**. Business-sensitive data lives in the **PRIVATE** `dotfiles` repo and is referenced by path. Never copy private data into this repo.

### PUBLIC (this repo)
- MCP server code (server.py, ebay/, business/)
- Generic eBay API integration logic
- Jinja2 template engine (code, not content)
- API research doc (`docs/research/`)
- README, CLAUDE.md, pyproject.toml

### PRIVATE (dotfiles repo — never copy here)
- Business rules, listing strategies, and research docs
- Listing skill with product-specific rules
- Listing HTML files and product photos
- Any data that identifies the seller, products, or business strategies

### What NEVER goes in this repo
- Listing content with real product data
- Business strategies or pricing decisions
- Product-specific lookup results or mappings
- Inventory details, stock levels, product categories
- Customer data, order details, serial numbers
- eBay credentials (.env already gitignored)
- Store username or eBay profile URL
- File paths that reveal business folder structure
- **Secret-scan alert logs** — when `issue-body-scan.yml` or commit-message-scan CI fires, log the event in the PRIVATE channel at `~/.claude/projects/-home-hoiung-DevProjects/memory/secret_scan_leak_log.md`. NEVER create a public GitHub issue for leak tracking — a `[Private]` prefix does NOT make an issue private. See `feedback_public_artefact_leaks_in_issues.md` for the rule.

## Documentation Links
- Project README: `README.md`
- API Research: `docs/research/`
- Skill (private): `~/.claude/skills/ebay-seller-tool/SKILL.md`
  - **Pricing Review Workflow** subsection (#13 — live 2026-04-25): full sweep procedure + 4-phase new-listing flow + verdict→action mapping. Cadence: weekly via skill prompt when `pricing_review.md` `last_full_review` is >7 days.
- Business rules (private): `../ebay-ops/docs/research/ebay/`
- Business memory (private): `~/.claude/projects/-home-hoiung-DevProjects/memory/user_ebay_business.md`
- Pricing review state (private): `~/.claude/projects/-home-hoiung-DevProjects/memory/pricing_review.md`
- Pricing elasticity log (out-of-repo): `~/.local/share/ebay-seller-tool/price_snapshots.jsonl`
- **Default-shipping policy POISONED (durable rule)**: `~/.claude/projects/-home-hoiung-DevProjects/memory/feedback_ebay_default_shipping_poisoned.md` — after the 2026-05-26 permanent fix, `build_add_payload` + `build_revise_payload` attach NO `SellerProfiles` block at all (3-incident shipping-poison history; eBay auto-fills missing policy slots from account defaults, destroying inline shipping). `_build_seller_profiles_block` raises `NotImplementedError`. `_REQUIRED_SELLER_PROFILE_ENV_VARS = ()`. `scripts/apply_returns_policy.py` is hard-refused without `--i-acknowledge-shipping-corruption`. Source of truth: account-level eBay Simple Delivery + manually-set free shipping.

### Comp-filter quality config (Issue #14 + #444 Part B)
- `config/pricing_and_content.yaml` `comp_filter:` block (PUBLIC — generic only) — Layer-1 binary thresholds + Layer-2 deductions + generic hard-reject categories (broken_or_parts/bundle) + condition_equivalence (numeric Phase 2.3 classes). The product-specific taxonomy — series_names (+ the series-distinctness HARD CONTRACT), caddy_mismatch_patterns, sibling_allowlist, preserved_phrases, mandatory_by_drive_class, and the storage-specific hard-rejects (external/wrong_category) — relocated to the PRIVATE ebay-ops overlay, deep-merged at runtime via `EBAY_LISTING_DATA_DIR` (#45 category-agnostic refactor)
- `condition_equivalence` is read by BOTH `score_apple_to_apple` Dim 3 (existing) AND `_sync_find_competitor_prices` orchestrator (#444 Part B): single source of truth, two consumers. Orchestrator dispatches one Browse API call per equivalence-class member and dedupes by `item_id` before reaching the pipeline.
- `config/fees.yaml` `outlier_rejection:` block — Issue #14 Phase 4 IQR-based price-outlier knobs
- Code: `ebay/browse.py` — `_fetch_one_condition_id` (#444), `_sync_find_competitor_prices` (#444 orchestrator), `filter_low_quality_competitors`, `score_apple_to_apple`, `drop_price_outliers`, `run_comp_filter_pipeline` aggregator
- Tests: `tests/test_comp_filter.py` (46 tests, Issue #14 phases + Stage 5 regressions) + `tests/test_browse.py` (24 tests including 10 new #444 equivalence-class tests)
- Diagnostic: `scripts/measure_comp_quality_distribution.py` — calibrate Layer-1 thresholds against a live sweep cache; `scripts/sample_invocation_issue444.py` — AP #18 live sample invocation for the equivalence-class loop

---

*Template Version: SST3.0.0*
*Last Updated: 2026-04-10*
