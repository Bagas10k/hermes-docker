---
name: application-auth-security
description: Use when implementing auth, roles, or tenant access.
version: 0.1.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [security, authentication, authorization, rbac, tenancy]
---

# Application authentication and authorization

## When to Use
Login/session flows, role-based permissions, tenant isolation, protected APIs, uploads, webhooks, and security review of business applications. This is defensive application development, not permission to probe unrelated systems.

## Prerequisites
Read the project's auth middleware, session/storage strategy, trusted identity provider documentation, role model, and test setup. Use maintained libraries already adopted by the project. Never invent cryptography or expose credentials in tool output.

## Procedure
1. Map subjects, resources, actions, roles, ownership, and tenant boundaries. Write an explicit allow/deny matrix; default deny and check authorization on every server entry point, not just page navigation.
2. Reuse a maintained identity/session solution. For password authentication use its supported modern password hashing and reset flow. Ensure reset tokens are expiring and single-use. Avoid account enumeration in login/reset errors.
   - When signup must return to login, trace every supported route from registration through verification to login: check server session/token issuance, client state and credential storage, and the post-verification redirect independently. Make verification activate the identity without authenticating the caller; issue credentials only on explicit sign-in. A redirect to login alone can hide a session already issued by the server or saved by the client.
   - Before adding a signup identifier, confirm the ownership-verification channel and delivery provider before declaring that path ready. Keep existing methods working and do not mark an unproven contact as verified. Use synthetic identities and a test delivery adapter for application tests; label real-provider delivery untested unless exercised separately.
3. Verify session rotation after login/privilege change, expiration, revocation/logout, and secure cookie attributes. Set HttpOnly, Secure in HTTPS deployments, and appropriate SameSite. Apply CSRF protection to cookie-authenticated mutations; CORS is not authorization or a substitute for CSRF protection.
4. If using JWTs, verify signature with an algorithm allowlist, issuer, audience, expiry, and applicable not-before claims. Decoding a token does not validate it. Define refresh-token rotation/revocation rather than indefinitely trusting tokens after logout.
5. Derive identity and tenant scope from trusted server context. Ignore client-supplied ownership or role fields unless specifically authorized. Apply object-level access checks to lists, details, mutations, exports, background jobs, and file downloads.
6. Validate request shape and bound sizes. Use parameterized database access, output escaping, and deliberate rich-text sanitization. Restrict uploads by content/type/size and store outside executable paths. For outbound URL fetching, consider SSRF including redirects and private-network targets.
7. Add rate limits to abuse-sensitive flows. For webhooks verify provider signatures against the raw body, freshness where supported, and replay/idempotency behavior. Do not retry non-idempotent mutations blindly.
8. Write tests for unauthenticated access, wrong role, another user's ID, cross-tenant access, expired/revoked sessions, mass assignment, and direct endpoint access bypassing the UI. Include positive tests for permitted operations.
9. Review error responses, logs, audit records, dependency advisories, and secret handling. Audit relevant privileged changes without recording passwords, tokens, or unnecessary PII. Never run a bulk dependency fix without inspecting compatibility and the diff.

## Admin-managed login accounts

- Separate employee/contact master data from login identities; creating a staff record must not silently grant application access. Keep the product's approved roles and permission matrix rather than introducing an unrequested permission builder.
- Require Admin authorization for list/create/update at the server boundary and recheck the actor inside the write transaction; a hidden menu is not a permission check. Never default a missing role to a privileged or usable role in an authorization decision.
- Preserve at least one active administrator under a serialized transaction; forbid self-disable/self-demotion and guard unresolved ownership such as an open cashier shift before changing its owner's access.
- Revoke existing access after sensitive account changes: advance a stored authentication version, rotate remember credentials, invalidate persisted sessions, and reject stale or disabled identities on the next protected request. Do not claim this cancels already-running requests.
- Select response fields explicitly, clear password inputs on success/close, and audit actor/target IDs plus changed field names and role/status transitions without password values, hashes, tokens, or unnecessary personal data. Use deactivation rather than deleting identities referenced by transactions.
- Test allowed and denied real endpoints, not test-local replacement routes; match login identity and session metadata when switching test actors. Keep the production login/account set unchanged during verification unless an actual account operation is explicitly authorized.

For the ordered schema, locking, session-stamp, and verification recipe, load [Account lifecycle management](references/account-lifecycle.md).

## Pitfalls
Disable automatic WebSocket upgrade subscriptions in reverse-proxy middleware when enforcing a central upgrade guard; otherwise an independently registered upgrade listener can bypass the HTTP authentication middleware. Explicitly dispatch only approved path prefixes after both session and Origin validation.

When reusing upstream session status, require an explicit authenticated result with authentication still enabled, reject upstream redirects/errors/timeouts, and forward only the intended session cookie. Test against an isolated status server and separately document any untested production login or upstream revocation limitations.

Repair obsolete Laravel role tests by explicitly authenticating an active role-owning model with `actingAs` (or a real super-account session ID), not by weakening middleware or globally converting every session into a login. When authorization uses a session stamp, make the test login helper bind both identity and authentication version, e.g. `withSession(['v2_auth_stamp' => [(int) $user->id, (int) $user->auth_version]])` before `parent::actingAs(...)`. Keep stale-session tests separate: establish a valid stamped login, change the stored version/status, then issue another request without calling the helper again. Otherwise the helper would refresh the very stale state the test must reject. Clear stale super-account session keys when switching staff identities. Seed FK parents before children, and allocate standby resources per positive logistics case rather than selecting the first driver, which may be busy from another case. Retain failed early-run evidence: a green default-order suite can hide empty-ledger defects after preceding tests create journals.

When login eligibility depends on both an account flag and a linked lifecycle record (such as employment), define one effective-access predicate: the account must be enabled and the linked record must be in an explicit allowlist. Keep separate identities such as super-admin or intentionally unlinked service accounts on their explicit auth path; fail closed for a populated but dangling link. Re-read the account and linked record from storage at login and on each protected request/heartbeat, because Laravel's auth guard may reuse a stale in-memory user or relation; invalidate the session when the effective predicate turns false. Do not overwrite the account's independent enable/disable flag as a side effect of a linked record change unless reactivation semantics are explicitly designed—otherwise reactivating the linked record can silently re-enable a manually disabled account. Test positive and negative statuses, dangling links, independent account disablement, and the in-session status transition through the real auth/controller/middleware paths on a disposable database. Keep fixture enums, required fields, foreign keys, and target-engine behavior faithful to the schema; fix invalid fixtures rather than weakening the desired assertion.

Hidden buttons, client-side route guards, unpredictable IDs, and a working login screen do not constitute authorization. A permissive CORS policy does not grant safe access control. Never call a system secure merely because a scanner reported no findings.

For Telegram portal login, derive authorization from an explicit numeric owner/allowlist, never a home-channel ID or username. Read-only `getMe` can verify the bot identity without interfering with gateway updates/webhooks. Keep bot credentials server-side outside public roots. The legacy widget requires BotFather `/setdomain`; a real `Bot domain invalid` response must leave login fail-closed until the user links the domain. Its signature does not bind an application nonce: combine browser-bound single-use challenges, CSRF, freshness and global proof replay protection, and document that OIDC nonce/PKCE provides stronger binding. Strip portal session cookies before forwarding to native upstream apps, and recheck long-lived WebSocket sessions after revocation.

## Telegram Mini App control surfaces

- Exchange fresh signed `Telegram.WebApp.initData` for an owner-authorized session; reject duplicate fields, malformed form encoding, nonnumeric identity, stale/future timestamps, and replay. Decode `+` as space before HMAC canonicalization. Persist proof consumption and session creation atomically; corruption or persistence failure must fail closed, not silently reset the anti-replay store.
- Keep all data, capabilities, unknown API paths, and SSE behind a central authentication boundary. Missing auth modules must abort startup, never install a permissive fallback. Apply private no-store policy to API responses as well as static/login responses.
- Distinguish top-level mobile WebViews from Telegram Web desktop iframes. A secure cookie with Origin/CSRF checks can be the primary transport; if bearer fallback is needed, keep the opaque token in memory only and use streaming `fetch` headers for SSE, never query tokens. Test real Telegram separately from an injected fixture SDK.
- A process-local Hermes registry cannot be controlled by launching another gateway and reusing session IDs. Scope controls to a transport-bound native process or to explicitly app-owned workers; do not advertise inferred reachability or mark a status label change as a completed action.

## Segregation of Duties (ERP / finance paths)

Role checks are not internal control. When a system moves money, inventory, or approvals, enforce the separation of FOUR functions: otorisasi (approve), pencatatan (record), penyimpanan aset (hold the asset), rekonsiliasi (reconcile).

Forbidden combinations, enforced at ASSIGNMENT time not at transaction time:
- `O + S` and `P + S` within the same cycle (e.g. approving payments while holding cash; recording receipts while receiving goods).

Why assignment-time: if the dangerous combination can never be granted, the system can never enter a dangerous state. Granting is the choke point, not execution.

Implementation shape (see `erp-engineering-doctrine` for the full DDL and test suite):
- Model permissions as ATOMIC grants (`jurnal.buat`, `kas.keluarkan`), never as coarse roles. Adding a new role must not silently open a forbidden combination.
- Store the forbidden pairs in a table (`larangan_sod`) so the rule is data, reviewable and auditable, not buried in code.
- Enforce with an `AFTER INSERT` trigger on the grant table — it must check the state AFTER the new row lands, or it misses the case where the new grant itself is the second half of the forbidden pair.
- Four-eyes on the document: the approver must never be the document creator. Check it in the approval path, not the UI.
- Approval thresholds by amount (`matriks_persetujuan`) must cover `[0, infinity)` with no gaps. A gap means documents at that value cannot be approved — or worse, slip through as "no rule found".

Small-organisation compromise: you cannot separate four functions across three employees. Use COMPENSATING CONTROLS (owner reviews exception reports weekly, external accountant reconciles the bank, hard value thresholds) — never disable the SOD trigger because it is inconvenient. If the trigger is configurable per tenant, changing that configuration is itself an audited event.

Pitfalls specific to this area:
- A permissive `role` column with a single `WHERE` clause is not segregation of duties.
- Hiding the approve button for the creator is not four-eyes; the server must reject it.
- If the SOD matrix is not verified for gaps and consistency, it silently degrades as the org chart changes.

## Verification
When an application provider or container entrypoint automatically migrates on startup, bypass the entrypoint for regression runners and set the disposable DB configuration before providers boot. Seed only explicit test fixtures; disable schema self-healing through its existing test/cache switch without editing the provider. Use a network-isolated container with in-memory SQLite only if the relevant schema and queries are compatible. First scan the migrations for raw engine-specific DDL (for example, `ALTER TABLE ... MODIFY COLUMN ... ENUM`); use a disposable instance of the target engine when the test depends on that behavior. Set and check the test database target before migrations or fixtures; a loaded SQLite driver alone does not establish parity. In custom regression runners, ensure uncaught assertions exit nonzero because a framework console renderer may otherwise mask a failure.

When reusing a Docker image's Composer vendor tree, run the isolated checkout at the image's original application path (inside a disposable container), or regenerate its autoload map. Optimized Composer classmaps can otherwise silently load stale application classes from the image even when bootstrap/routes come from the checkout; verify source paths before trusting regression failures or passes.

Run the permission matrix against a local/test system using distinct test identities. For signup without automatic login, use a fresh unauthenticated client: assert verification succeeds without issuing or persisting authenticated credentials, the app returns to login, a protected request is still denied, and explicit login then grants the expected access. Run the server assertion on each supported signup path and verify the navigation/storage contract on the actual client. Report tested paths and residual risks; only test remote environments within the user's authorized scope.
