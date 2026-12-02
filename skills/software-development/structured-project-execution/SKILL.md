---
name: structured-project-execution
description: Use when onboarding or executing project task DAGs.
version: 0.1.0
author: Hermes Agent
license: MIT
related_skills:
  - long-horizon-app-building
  - upnormal-ui-architecture
  - subagent-lifecycle-management
  - fullstack-systems
metadata:
  hermes:
    tags:
      - ProjectExecution
      - StructuredWorkflow
      - TaskDAG
      - TwoPhaseBuild
      - AntiCowboyCoding
      - AntiABS
---

# Structured Project Execution & Workflow Engineering

Orchestrate complex software and system development through structured Directed Acyclic Graph (DAG) phases and strict milestones. Eliminates reactive cowboy coding, silent execution, cognitive overload, and unverified success claims through a mandatory Two-Phase build workflow and the 5-Stage Flight Plan.

## When to Use
- Building new applications, dashboards, or multi-tier services from scratch.
- Executing multi-step engineering tasks requiring sequential or parallel sub-phases.
- Preventing cognitive overload during web construction by separating structure from aesthetic styling.
- Major refactoring, database migrations, or public reverse proxy cutovers.

## Prerequisites
- Target runtime environment (Node.js, Python, PHP, or Go) accessible via `terminal`.
- Execution state tracking file at `build_tracker.json` in the current working directory.
- Standard Python 3 runtime for the tracker script (`scripts/flight_plan_tracker.py`).
- During Stage 1, verify `AGENTS.md` and `.onefreq/`; if either is missing, run `docbuddy-adopt .` at the repository root before source edits. The wrapper performs non-overwriting template adoption only. If unavailable, `docbuddy adopt .` is the equivalent bootstrap; review project docs afterward. **Exception — repo-native protocol:** if the repo already ships its own agent contract (AGENTS.md plus a PROTOCOL/PLAN doc and a task file such as `plan/tasks.yaml`), that contract governs: do not run docbuddy-adopt or add `build_tracker.json`/`.onefreq/` into the repo without asking, because such repos usually forbid out-of-deliverable files and stray artifacts; use the repo's own task status + log as the durable tracker, and keep any Hermes tracker outside the repo (scratch dir).
- Read the project brief, architecture, verification contract, current state, and existing build docs. Initialize `build_tracker.json` and create/complete the canonical README build path during Stage 1 (or, under a repo-native protocol, confirm its task file/log serves this role). **These are Stage 1 exit gates and must be ready before implementation coding begins.**
- Keep proposal enrichment separate: `docbuddy propose` → inspect diff/scope → `docbuddy apply` only after explicit approval. Follow `project-build-documentation`; update canonical docs and `.onefreq/` state when milestones change facts or status.

## How to Run
Initialize and track the project flight plan using the `terminal` tool:
```bash
# Initialize a new project flight plan
python3 scripts/flight_plan_tracker.py --init "Project Name"

# Update active stage status
python3 scripts/flight_plan_tracker.py --set-stage 1 --state completed --proof "HTTP 200"

# Confirm aesthetic vibe with user
python3 scripts/flight_plan_tracker.py --vibe "Swiss Editorial Modern"

# View current DAG progress
python3 scripts/flight_plan_tracker.py --status
```

## Quick Reference
- **The Two-Phase Engineering Law:**
  - *Phase 1:* Structure & Function First (Grid layout, DB schema, API CRUD, state management, barebones wireframe).
  - *Checkpoint:* Vibe & Theme Confirmation (Ask user: Elegant, Fun, Industrial, Swiss, etc.).
  - *Phase 2:* Aesthetic Craftsmanship (Live internet reference query + 5 Hermes Taste Lenses).
- **The 5-Stage Flight Plan:**
  - Stage 1: Discovery & System Audit (Port & DB inspection).
  - Stage 2: Public Task DAG Checklist (Numbered roadmap in opening turn).
  - Stage 3: Contract Lockdown (Deterministic finish line: exit code 0 / HTTP 200).
  - Stage 4: Bounded Sprint & Micro-Milestone Pulse (30-minute job ceiling, at most 3 attempts per same error, max 60-second silence). For CLI/tool repositories, build and exercise the smallest useful executable slice early; tell the user plainly what program is being built and show the first concrete proof before expanding scope. Keep progress updates brief and artifact-centered, not phase-centered. When a limit is reached, stop the loop and report verified findings, confirmed changes, checks not run, and unresolved work. If the user asks for a report without further tool use, stop immediately; report only from evidence already collected and do not re-run probes. Otherwise end incomplete work with explicit **Continue** (remaining tasks, added estimate, risks, next verification) versus **Pause/Stop** (safe state), recommend one, and wait for user approval before a new contract.

- **Delivery target lock:** If the user requests a published repository/link, make the remote repo and verified link acceptance criteria, not optional polish. After the focused local test passes, keep generated artifacts out (`__pycache__/`, `*.py[cod]`, local trackers); stage only intended source, tests, docs, and supplied assets, then run `git diff --cached --check`, commit, and publish with the authenticated GitHub CLI (for example `gh repo create OWNER/NAME --public --source . --remote origin --push`). Read back `gh repo view OWNER/NAME --json nameWithOwner,isPrivate,url`, verify `git ls-remote origin refs/heads/main`, and check the public README URL returns HTTP 200 before reporting the link. Confirm publication rights for bundled material and disclose an unset license accurately; do not imply that public visibility grants reuse rights or let speculative release ceremony displace the requested working artifact. State blockers promptly and distinguish local implementation from published status.

- **MVP over coordination overhead:** Delegate only bounded independent implementation or QC; do not let multi-agent ceremony, repeated audits, or a growing test suite delay the first runnable tool. Make the first runnable artifact explicit to the user early. After a focused test failure, identify the precise false assumption/branch, make the smallest regression-backed correction, and run one bounded verification pass; do not claim the earlier passing count still applies after edits or let verification turn into an open-ended loop.

- **User status question:** If the user asks whether you are actually building a program or why it is taking time, answer directly with the artifact type, what currently runs, the latest observed test result (including the newest failure if any), and whether a repository link exists yet. Avoid another plan or process recap; if work remains, immediately continue with the smallest concrete step rather than ending on status alone.
  - Stage 5: Fixed Evaluation Gate & Atomic Promotion (Independent QC audit).
- **Anti-ABS Rule:** Never claim completion without direct runtime evidence (`KNOWN`, `LIKELY`, `UNCERTAIN`, `UNKNOWN`).

## Procedure

1. **Conduct Discovery & System Audit (Stage 1):**
   Inspect repository guidance, docs, and runtime prerequisites before editing. Confirm `AGENTS.md` and `.onefreq/`; if either is missing, run `docbuddy-adopt .` from the repo root (non-overwriting template copy only), then inspect the adopted contracts. Read project brief, architecture, verification contract, current state, README/build instructions, and relevant tests. Identify database tables and ports only when relevant. Define path boundaries and avoid duplication. For an isolated preview of a live app, verify the destination inventory (including symlinks) against exclusions for live config, uploads, dumps, and other private/runtime data; confirm the separate database and other stateful targets before booting or testing. An exclusion list or a successful later dependency check does not establish that the copy is complete and free of sensitive data. **Before Stage 1 exits or implementation begins, initialize `build_tracker.json` and create/complete the canonical README build instructions.** Enrich existing architecture/verification docs only via propose → diff review → approved apply.

2. **Lock standards evidence and cross-document contracts before publishing a project plan:**
   For work whose core behavior depends on a payment, security, protocol, or regulatory standard, distinguish educational/regulatory summaries from normative technical specifications. Use the former only for the claims they actually support; use the relevant official technical specification and revision to establish field encodings, validation, and transformation rules. Vendor API docs establish that vendor's integration contract, not universal acceptance of a locally generated payload; code repositories and blog posts are implementation references, not normative proof. Cite the exact source beside each consequential requirement. If the technical rule cannot be verified, mark it `UNKNOWN` and make discovery a hard prerequisite that blocks dependent implementation—never turn a familiar tag/value or checksum into a confirmed requirement by inference.

   When producing `PRD.md`, `PLAN.md`, and `TASKS.md`, map each requirement to tasks and binary evidence, then cross-check terminology, tag/field invariants, filenames, exit codes, prerequisites, and status labels across all three files. A task DAG must not label implementation ready while its standards gate is unresolved. Fix contradictions before delivery; after edits, rerun a bounded check against the final files and report any remaining failure rather than calling the package complete. For QR/image generation, require a real encoder and an independent decode/readability check; valid-looking SVG/XML or a hand-drawn matrix is not proof of a scannable QR.

3. **Publish the Public Task DAG (Stage 2):**
   Initialize the DAG tracker with `scripts/flight_plan_tracker.py --init "<Project Name>"` via `terminal`. Present the numbered checklist to the user in the opening turn:
   ```text
   📋 RENCANA EKSEKUSI PROYEK:
   • ⏳ 1. [Fondasi] Setup skema database & model
   • ⏳ 2. [Backend] Routing API CRUD & wireframe grid
   • ⏳ 3. [Checkpoint] Konfirmasi vibe & tema visual dengan user
   • ⏳ 4. [Frontend] Pematangan style Upnormal (Live Search + 5 Lensa)
   • ⏳ 5. [Verifikasi] Uji E2E login/transaksi & rilis produksi
   ```

3. **Execute Phase 1 — Structural Grid & Functional Engine:**
   Scaffold CSS Grid/Flexbox containers, database migrations, backend routes, and basic CRUD handling. Keep visuals clean, neutral, and barebones. Update tracker milestone via `terminal`:
   ```bash
   python3 scripts/flight_plan_tracker.py --set-stage 2 --state completed --proof "CRUD Endpoints Verified"
   ```

4. **Execute Checkpoint — Confirm Vibe with User:**
   Pause execution once Phase 1 is verified running. Ask the user directly:
   *"Sistem dasar dan tata letak grid sudah berjalan stabil. Untuk tahap pematangan visual, Mas Bagas ingin tema dan vibe rasanya seperti apa (misal: Elegan, Fun Neo-Brutalist, Industrial HUD, Swiss Modern, dll)?"*
   Record the confirmed theme:
   ```bash
   python3 scripts/flight_plan_tracker.py --vibe "Swiss Modern"
   ```

5. **Execute Phase 2 — Aesthetic Craftsmanship & Upnormal Styling:**
   Active web reconnaissance is mandatory before styling. Search live internet references matching the confirmed vibe (`web_search`), rather than relying on model training weights. Filter candidates through the 5 Hermes Taste Lenses (WCAG AAA >= 7:1, 60 FPS in-place morphing, custom anti-native controls, direct text branding). Polish the interface without breaking Phase 1 functional invariants.

6. **Conduct Independent QC Audit & Atomic Promotion (Stage 5):**
   Record proof per acceptance criterion: source inspection supports diagnosis, an inspected diff supports implementation, and a check of the real route or browser flow supports runtime behavior. Verify delegated output against the artifact; task dispatch or a worker's report is not proof of implementation. For compound commands, keep the result of each critical step visible and fail on required-step errors; a wrapper's final exit code or truncated output cannot prove all substeps passed. Promote only after the scoped runtime and regression checks pass, and report deploy status separately from preview verification.

## References
Load deep architectural references on demand using `skill_view` (`name="structured-project-execution"`, `file_path="references/<file>"`):
- `references/two-phase-system-then-vibe.md`: Complete specification for separating structural wireframes from vibe-driven aesthetic styling.
- `references/five-stage-flight-plan.md`: Discovery, Public Task DAG, Contract Lockdown, Bounded Sprint with 60s pulse, and Fixed Evaluation Gate.
- `references/subagent-parallel-vs-serial-pipeline.md`: Runtime parallel concurrency vs serial estafet pipelines, sparse file allocation, and contention locks.
- `references/anti-abs-verification-matrix.md`: Epistemic classification (`KNOWN`, `LIKELY`, `UNCERTAIN`, `UNKNOWN`) and empirical verification checklists.

## Pitfalls
- **Orientation request treated as a build order:** When the user asks to pull/clone a repo or "get acquainted" with it, stay read-only (no edits, installs, builds, branch creation) and deliver an orientation: what the product is, current state with counted evidence, how the repo expects work to be driven, cross-document inconsistencies found, environment/platform mismatches, and ONE recommended next step. Starting the first task unasked violates the repo's own task-claiming protocol. Checklist in `references/five-stage-flight-plan.md` (Stage 1, repo-native plan onboarding).
- **Project design doc vs Hermes default aesthetic:** When the repo ships its own design spec (tokens, screens, UI copy), it overrides Upnormal/Hermes default styling; say so in the orientation so later UI tasks don't drift.
- **Premature Polishing Trap:** Styling colors, gradients, and animations before the database and CRUD endpoints work. Strictly adhere to Phase 1 first.
- **Silent Rabbit Holes:** Spending over 60 seconds debugging without sending a progress pulse to the user.
- **Silent Infinite Tool Loops & Failing to Fail-Fast:** When a backend command, script, or patch encounters repeated errors, the agent must NEVER loop silently (e.g. running 50–100+ turns leaving the user in an endless loading state). Enforce `hard_stop_enabled: true` and a strict turn ceiling (`max_turns: 25`). If a tool fails 3 times with the same error or cannot make progress after 3–4 tries, HALT immediately, emit the concrete error output and root blocker directly to the user, and present clear next options.
- **Defaulting to AI Model Training Hallucinations Instead of Live Design Research:** In Phase 2 or any UI/UX overhaul, models default to generic AI training tropes (purple/cyan gradients, cookie-cutter cards, bad contrast). Agents MUST actively query live internet references via `web_search` (Godly, Mobbin, Siteinspire, curated design systems) before writing CSS/templates, and cite the concrete design patterns adopted.
- **Self-Grading Bias:** An agent declaring its own code bug-free without running independent verification commands.
- **Context Amnesia:** Forgetting earlier architectural constraints during long sessions. Always re-read `build_tracker.json` via `read_file`.

## Verification
Initialize and inspect tracker status via `terminal`:
```bash
python3 scripts/flight_plan_tracker.py --status
```
Verify that the output displays the active project name, stage statuses, and confirmed vibe without exceptions.
