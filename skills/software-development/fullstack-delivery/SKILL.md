---
name: fullstack-delivery
description: Use when testing or releasing full-stack applications.
version: 0.1.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [ci, cd, docker, testing, deployment, observability]
---

# Full-stack verification and delivery

## When to Use
Preparing CI, Docker/Compose development environments, release workflows, staging verification, or operational readiness for stateful applications.

## Prerequisites
Discover actual package scripts, lockfiles, CI provider, runtime versions, infrastructure manifests, and existing deployment docs. Use `terminal` for actual commands; do not assume npm, a hosting provider, Docker engine readiness, or production credentials.

## Authorized revisions to an existing application
1. Convert each requested behavior into one acceptance item with its target source/runtime and an observable pass condition. Use the existing application and its established deployment path; do not substitute a clone or rebuild when the user authorized an in-place revision. Keep implementation, deployment, and behavioral verification as separate states for each item.
2. Before a data-affecting edit, establish the applicable rollback material: database dump, changed source, and uploads when relevant. Inspect any existing backup before creating redundant copies. Record exact paths and check nonempty/readable contents with format-appropriate integrity checks, such as `gzip -t <dump.sql.gz>` and `tar -tzf <archive.tar.gz>` through `terminal`; retain private listings locally. Report backup levels separately: present, integrity-checked, and restore-rehearsed. A readable archive does not prove a successful restore; rehearse only in an authorized isolated target, never over the live database.
3. After minimal discovery and backup checks, patch the named behavior and run its focused verification rather than repeating broad inspection. Carry out the already-authorized scope without asking for the same permission again; escalate scope expansion, unapproved destructive actions, or risk to another project. Finish with the actual acceptance results, not a presentation of the plan.

## Procedure
1. Define gates from the repository: reproducible dependency install, lint, typecheck, domain tests, API/database integration tests, production build, and end-to-end smoke tests. Match tools already in use. Label new proposed tooling rather than pretending it exists.
2. Test business rules with focused unit tests and persistence/authorization with real integration boundaries. Use disposable test data. For browser tests use accessible locators, deterministic setup, observable waits, and retain failure traces/screenshots. Avoid arbitrary sleeps and retries that conceal regressions.
3. Exercise a core scenario through the UI and server: authenticate, perform an authorized mutation, reload, assert stored state, then assert an unauthorized identity cannot access it. Verify failure/empty/loading states relevant to the change.
4. If containers are requested, use multi-stage builds, a non-root runtime where feasible, locked dependencies, a .dockerignore, and explicit runtime config. Keep secrets out of images/build args. Bind development ports to loopback by default. Health checks must reflect meaningful readiness, not just a running process.
5. For Compose, validate with `docker compose config --quiet` without dumping resolved secrets; verify the engine with `docker info`. Wait for actual health endpoints. Preserve named database volumes; never use `down -v` or prune as routine troubleshooting. Explicitly confirm destructive cleanup scope.
6. Build CI with minimal permissions, explicit service dependencies, lockfile-based installs, and protected secrets. Do not expose deployment credentials to untrusted pull requests. Record required checks and produce useful failure artifacts without secrets/PII.
7. Prepare a release runbook: immutable artifact identity, configuration variable names, migration sequencing, health checks, smoke tests, monitoring, rollback/forward-fix conditions, and accountable target environment. Database rollback needs its own plan.
8. Configure useful structured logs and request IDs; identify error, latency, and resource signals. Include background-job failures, retry limits, idempotency, and shutdown behavior when those components exist. Do not add infrastructure that the application does not need.
9. Deploy only when the target and authorization are explicit. Finish source, tests, and the target-engine migration rehearsal before holding ingress. Execute the bounded maintenance/cutoff-backup/apply/readback/reopen sequence in one controlled procedure with restoration in `finally` or a shell trap; do not leave recovery dependent on another user message. If code restoration is required, restore only the named release files, retain already-applied additive migration history, and never automatically restore a database that may contain new transactions. Persist the actual maintenance state and verify both internal and public readiness after reopening; a cleanup attempt is not evidence of recovery. A successful CLI exit is not sufficient evidence of a working release.

## Pitfalls
- Built, unit-tested, browser-tested, deployed, and production-ready are different claims.
- Read the detected recipe and every readiness status before summarizing an umbrella verifier. A successful Vite build or dev-server readiness at an HTTP 404 proves only that asset tooling started; run the framework/domain suite and an application route/browser smoke test separately, and report each evidence boundary explicitly.
- Mocks are suitable at controlled external boundaries, not proof that the real integration works.
- Never modify the running Hermes installation's dependencies as part of an application's setup.
- Package managers, DB runtimes, and MCP connectors should be installed for a concrete project need, not to inflate the skill catalog.
- Laravel feature suites with a `:memory:`-only guard (RefreshDatabase that throws on anything but `:memory:`) fail against a file SQLite. Run them with `DB_CONNECTION=sqlite DB_DATABASE=:memory:` env overrides — via `docker exec -e` when the suite lives in a container — not against the app's configured DB, and do not weaken the guard.
- Before declaring a change "live" or "not deployed", verify how the running container obtains its code: `docker inspect --format '{{range .Mounts}}{{.Source}}=>{{.Destination}} {{end}}' <container>`, then grep the expected change inside the container. A bind mount serves edits immediately; a baked image does not.
- When a disposable Laravel harness borrows `vendor/` from an old image, assert the actual application class filename with `ReflectionClass::getFileName()` and match its SHA-256 to the candidate before interpreting behavior. Composer's optimized classmap can still resolve `App\\` to the baked image even after copying candidate source or adding a PSR-4 path. Remap the relevant application classmap entries as well as PSR-4, or generate a candidate-local autoloader in the isolated writable workspace; never regenerate the production autoloader merely to run QC.

## Private knowledge-ingestion verification
- Exercise uploads through an isolated app using the real signed challenge/verify flow with a temporary issuer and database; never insert production sessions for tests.
- Pair a real tool-free inference smoke test with deterministic adapter tests. Label adapters as test doubles, require a provider-produced result for integration claims, and preserve generic durable failures instead of substituting summaries.
- Test graph projection on both JSON and SSE with title/path/content canaries; sanitized public geometry must use fresh objects and opaque identifiers, not merely hide UI labels.
- Browser-click upload controls after generated categories exist: a wrapping topbar and equal-z-index legend can cover an otherwise visible button. Assert hit-testing and desktop/mobile dialog overflow.

## Verification
When a full suite fails outside the touched feature, run the smallest failing selection once against the pre-change source in the same isolated runtime, database setup, clock/timezone, and dependency tree. Identical failing assertions support a pre-existing classification; do not patch unrelated business logic or call the full suite green. Report the feature suite, full suite failures/skips, and comparison evidence separately. For time-sensitive tests, distinguish month-end date arithmetic and future-in-day fixtures from a new feature regression; freeze time in the relevant test when fixing that test is authorized.

Persist a compact evidence record per acceptance item: target path/symbol or URL, source revision or diff identity, actual command/action, exit/status and substantive assertion, artifact path, and remaining untested boundary. Inspect the underlying result before assigning pass/fail; an inspection command exiting zero, an artifact filename, or a tool-output size proves none of the requested behavior.

After compaction or handoff, recover a needed fact from the exact source, saved report, or current runtime before repeating it as verified. Treat a prior assistant summary as a pointer to evidence, not the evidence itself. If output is missing, make one targeted recovery read/probe when permitted; otherwise mark the fact unverified instead of reconstructing it from metadata or plausible filenames.

List exact executed commands and their results; distinguish pre-existing failures from regressions. State which services were real, mocked, or unavailable. For multi-revision delivery, account for every requested item and distinguish absent, implemented-but-untested, tested, and live-verified. Report backup evidence separately from application test evidence. End with changed behavior, evidence, and remaining risks rather than a replay of the process.
