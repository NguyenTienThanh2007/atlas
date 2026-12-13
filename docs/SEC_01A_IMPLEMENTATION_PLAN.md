# SEC-01A: implementation plan (design only)

**Status: DESIGN BASELINE — G-0 COMPLETE; NO IMPLEMENTATION IN THIS PR.**

- D1–D4, D6–D8 and D11 are approved and recorded in `PRODUCT_DECISIONS.md` §§5–7.
- Other recommendations remain proposals unless separately marked approved.
- This documentation-only change makes no code, migration, database, credential, Docker,
  GitHub-settings or deployment change. Stage 1 merge remains subject to G-1.
- **Reconciled 2026-12-13 (§0a):** Option A ([PRODUCT_DECISIONS.md](PRODUCT_DECISIONS.md) §8) and the Stage 1
  pre-implementation audit findings. This is documentation only, and Stage 1 implementation is not authorised.

Baseline: `main` @ `aa3218a`. Architecture: [SEC_01A_SECURITY_ARCHITECTURE.md](SEC_01A_SECURITY_ARCHITECTURE.md)
("Arch"). Threats: [SEC_01A_THREAT_MODEL.md](SEC_01A_THREAT_MODEL.md) ("TM").

The approved product decisions (A-1..A-11, WS4-D*, WS4-4-D1..D10, EX-2) are **unchanged**.
WS4-4-D7 asks that "two people" check each classification. This plan proposes the way to *enforce*
that; it does not change what the decision says.

## 0. Corrections (2026-11-26, Stage 0 technical audit)

These corrections come from [SEC_01A_OWNER_DECISIONS.md](SEC_01A_OWNER_DECISIONS.md) §2. They were
tested on a disposable PostgreSQL 17.12 (results T1–T14 there); no existing database was touched.
The text below them is kept as first written, and each affected line is marked "(see C-n)". Where
the architecture document says otherwise (Arch §3.1 group grants, §3.2 "every security function
becomes SECURITY DEFINER", §3.4 schema mapping), these corrections supersede it.

| ID | Was | Correction |
| --- | --- | --- |
| C-1 | M1 "reassigns ownership" while running as `atlas_migrator` → `atlas_owner` | `atlas_owner` can neither take over nor `CREATE OR REPLACE` objects owned by the superuser ("must be owner", T2). Ownership transfer is a **bootstrap-superuser provisioning step before M1** |
| C-2 | M1 downgrade "restores … ownership"; the Stage 1 rollback restores ownership | `atlas_owner` can't give objects back to the superuser (T3). M1's downgrade restores function bodies and grants **and leaves ownership with `atlas_owner`**. Returning ownership is manual, as the superuser |
| C-3 | Person roles NOINHERIT, with EXECUTE granted to `atlas_curators`/`atlas_reviewers` | A NOINHERIT member can't use the group's EXECUTE (T5). Grant membership `WITH INHERIT TRUE, SET FALSE` (T7). Procedures check `pg_has_role(session_user, …, 'MEMBER')` |
| C-4 | `atlas_migrator` "NOINHERIT, member of `atlas_owner`" | Since PG 16, inherit and set are options of each grant; a role's NOINHERIT only sets the default (T1). Write the grant explicitly: `GRANT atlas_owner TO atlas_migrator WITH INHERIT FALSE, SET TRUE` |
| C-5 | "`SECURITY DEFINER` where it writes" for trigger functions; the guard checks `current_user = 'atlas_owner'` | A definer trigger always sees `current_user` = owner (T8), so the guard would pass for everyone. **Trigger functions stay INVOKER** (pinned `search_path`, qualified names). Only the entry procedures are DEFINER. An invoker trigger fired by a definer procedure sees `atlas_owner` (T9) |
| C-6 | `python -m app.ops roles` provisions existing volumes | That tool would need the superuser password in the app environment (contradicts Arch §5.2). Use one idempotent `roles.sql`: it runs as an init script on fresh volumes, and the operator runs it on existing volumes with `docker compose exec db psql -U "$POSTGRES_USER" -f …` |
| C-7 | (gap) | The official image's `pg_hba.conf` trusts every local and `127.0.0.1` connection inside the container (VERIFIED on `postgres:17-alpine`). Stage 1 ships a custom `pg_hba.conf` with no `trust` lines. Until then, `docker exec` on the db container gives a superuser shell without a password |
| C-8 | `models.py` gets "view-backed read models or `schema=`" | `schema='api'` would change `Base.metadata` (used by `alembic check` and the superuser test suite). Instead: same-name views in schema `api` plus `ALTER ROLE atlas_api SET search_path = api` (T10). Each view exposes every mapped column. Stage 1 starts with a spike that runs the API tests **as `atlas_api`** |
| C-9 | REVOKE TEMP/CONNECT from PUBLIC on `atlas` | Roles are cluster-wide. Revoke on **every** database (`atlas`, `atlas_test`, `postgres`) |
| C-10 | Default privileges remove PUBLIC EXECUTE | They cover only functions created later by `atlas_owner` (T11). M1 also revokes EXECUTE on the existing functions. DB-13 also asserts that no object is owned by `atlas_migrator` |
| C-11 | (rule) | `p_*` roles connect directly, one process per person, with no shared pool or pooler. `session_user` is the actor only in that model |
| C-12 | (gap) | Anchors detect changes made before the latest anchor only, and only if someone other than the operator holds them. Role dumps carry password hashes and are stored encrypted, separately (D10) |
| C-13 | §1 register: D7 and D11 "Blocks implementation? No"; §9 G-0 originally listed D1–D4, D6, D8 | §4 says the SEC-03 change "needs owner approval", and C-2 makes the M1 downgrade non-symmetric. So Stage 1 depends on D7 and D11. **Owner decision (2026-11-26):** G-0 scope includes D7 and D11, as recorded in [PRODUCT_DECISIONS.md](PRODUCT_DECISIONS.md) §5. The substantive D7 and D11 decisions are separately approved in [PRODUCT_DECISIONS.md](PRODUCT_DECISIONS.md) §6; D1–D4, D6 and D8 are approved in §7. |

## 0a. Stage 1 reconciliation (2026-12-13)

The Stage 1 pre-implementation audit, run on `main` @ `6e9c249`, produced these findings.

- **Evidence:**
  - code read at that commit;
  - disposable PostgreSQL 17.12 tests from 2026-11-26 on the same application code (no code
    change since `219856e`);
  - a read-only GitHub API check on 2026-12-13.
- **No existing database was touched.**
- The sections below are corrected in place, and each corrected passage is marked "(R-n)".
- The C table above stays as first written.

| ID | Was | Reconciled |
| --- | --- | --- |
| R-1 | Every `SECURITY DEFINER` procedure in Stage 2, while D4's guard change sits in Stage 1 | **Option A** ([PRODUCT_DECISIONS.md](PRODUCT_DECISIONS.md) §8). Stage 1 gets the non-identity-dependent entry procedures: per-record import, opening and closing ingestion runs, review recording with `last_verified_at` stamping, and classification recording. Typed curator/reviewer text passes through as legacy, unverified descriptive text. The existing CHECK constraints (identical names, reserved system names) are unchanged input validation, not authorisation: passing them grants no privilege, authenticates no one, and doesn't show two different people reviewed. Stage 2 adds authenticated identity only |
| R-2 | Stage 1 task 2 listed "reassign ownership" inside migration M1 | Ownership transfer, role creation and memberships, `atlas_api` role settings, database-wide ACLs, `CREATE ON DATABASE` for `atlas_owner`, and ownership and ACL of schema `public` are **bootstrap** work (superuser, operator-run, per database). M1 runs as `atlas_migrator`, which runs `SET ROLE atlas_owner` |
| R-3 | Stage 1 task 3: "`SECURITY DEFINER` where it writes" for trigger functions | Trigger functions stay `SECURITY INVOKER` (C-5, D4). Only the approved entry procedures are `SECURITY DEFINER`. Both use a pinned `search_path` and schema-qualified names. `pg_trigger_depth()` is never an authorisation boundary |
| R-4 | §6 Stage 1 rollback "restores the function bodies and ownership"; footer cites D10 | D11: restore function bodies and grants; remove the Stage 1 views, `api` schema objects, guards and procedures; ownership stays with `atlas_owner`, never handed back. Verified backup and integrity check before every migration stage (D11). D10's broader policy remains open |
| R-5 | Stage 1 acceptance listed DEP-1..DEP-3 | DEP-3 (backend not exposed in pilot mode) is a Stage 3 test. Stage 1 acceptance lists DEP-1 and DEP-2 only |
| R-6 | SEC-03 described as a view change only | Today `linkable_url(None)` (`backend/app/api/v1/schemas.py:138`) raises `TypeError`, and `EvidenceOut.source_url: str` can't hold `null` (`ValidationError` at `backend/app/api/v1/catalog.py:366`). Both were TESTED on 2026-11-26 in a disposable stack, through views. Stage 1 must make the API schema and the frontend types nullable. HTTP(S) URLs are kept exactly |
| R-7 | Views for "the reference tables" and every table | No `api.ingestion_runs` view, because `input_ref` can hold local `file://` paths (Arch §3.3). No `api.alembic_version` view |
| R-8 | Seed runs at backend start (`backend/Dockerfile:20`) | The reference seed runs in the one-shot `migrate` job under `atlas_owner`. `atlas_migrator` is NOINHERIT and must assume the role explicitly (`SET ROLE atlas_owner`), outside Alembic too. Setting the role through connection options is **untested and not selected** |
| R-9 | VERIFICATION_WORKFLOW §4: "the database sets `last_verified_at`" | Corrected there: Python (`backend/app/ingestion/review.py:56-70`) sets it today. Moving it into the review procedure is Stage 1 work under Option A, not existing behaviour |
| R-10 | Stage 4: "SEC-07 … operational setting change is still pending" | Read-only API check, 2026-12-13: `main` is protected. VERIFIED: 1 approving review, stale approvals dismissed, administrators included, force-push and deletion blocked, conversation resolution required. Required status checks are **not configured**. The enablement date is UNVERIFIED |

## 1. Owner decision register (approval status recorded in PRODUCT_DECISIONS.md §§5–7)

| ID | Decision | Context | Options | Advantages / risks | Recommendation (PROPOSAL) | Depends on | Blocks implementation? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Database principal architecture | Superuser everywhere (Arch §1.1); three roles are not enough (Arch §2, P5/P6e) | (a) 3 roles, as in the SEC-01 checklist row; (b) Arch §3: NOLOGIN owner, migrator, API, one role per person, definer procedures | (a) is simple but leaves P5/P6e/P7; (b) closes them and costs more grants and procedures | **(b) — APPROVED 2026-11-26** | — | **Yes**, for Stages 1–2 |
| D2 | How reviewer identity is authenticated | SEC-10, T-1, T-6 | (1) app OIDC; (2) a shared credential; (3) a DB role per person; (4) a context variable; (5) hybrid gateway | Arch §4.1 table | **(3) — APPROVED 2026-11-26** for the pilot; (5) only if a web review UI is approved later | D1 | **Yes**, for Stage 2 |
| D3 | Where accounts are managed | Who creates and revokes people | Inside ATLAS (`principals` table plus DB roles, provisioned by the owner) or an external IdP | Inside is simple at 2–3 people; external is needed for SSO | **Inside ATLAS — APPROVED 2026-11-26** for the pilot; the IdP is only for proxy sign-in (D8) | D2 | Yes, for Stage 2 |
| D4 | Does the DB enforce verification through stored procedures? | Invoker triggers force broad grants (P3a, P6c) | (a) keep triggers, grant tables; (b) `SECURITY DEFINER` procedures, no table DML | (a) keeps P5/P6e; (b) brings rewrite effort and tests | **(b) — APPROVED 2026-11-26**, with per-record import procedures so the Python validation in `importer.py` stays; trigger functions remain INVOKER (C-5). **Option A (2026-12-13):** non-identity-dependent procedures in Stage 1 (R-1) | D1 | Yes |
| D5 | Direct SQL by privileged operators | TM T-12, T-17 | Accept with detection; or separate duties (another person holds the superuser and the anchor) | Detection only vs real separation (needs a second trusted person) | **Accept and detect** (event trigger, hash chain, external anchor, integrity check) for the pilot; separate duties before G1 | D13 | No (Stage 4 detective work) |
| D6 | Remote private pilot before Q-7? | SEC-02 | No remote access until hosting is chosen; or a temporary VPN to the owner's machine | A host has to exist either way | **No remote access — APPROVED 2026-11-26** until Q-7 is decided and Stage 3 passes | Q-7 | Yes, for Stage 3 |
| D7 | SEC-03..SEC-06, SEC-09 in the same release? | Scope control | All in one release; or staged | One release is larger | **Staged (APPROVED 2026-11-26):** SEC-03 with Stage 1; SEC-10 with Stage 2; SEC-09 with Stage 3; SEC-04/05/06 as Stage 4; SEC-07 branch protection now | D1 | Yes (G-0; SEC-03 API behaviour change) |
| D8 | Authentication and session policy | Person DB credentials; proxy sessions | DB: SCRAM in a password manager, or client certificates. Proxy: OIDC with MFA, 8 h sessions | Certificates are stronger and need TLS to the DB | **APPROVED 2026-11-26:** individual client certificates if hosting supports them, otherwise individual SCRAM credentials; `VALID UNTIL` 90 d, connection limit 1, MFA on VPN and IdP, 8 h OIDC proxy sessions, separate Compose secret files, no `trust` lines | Q-7 | Yes, for Stages 2–3 |
| D9 | Audit identity retention and revocation | Reviews must stay attributable after someone leaves | Keep principals forever (NOLOGIN), or anonymise | Accountability vs privacy | **Keep forever** with a display name; personal data limited to name and role; revocation as in Arch §5.3. A legal check on personal-data retention may be needed (OPEN QUESTION) | — | No |
| D10 | Backup and recovery security | TM T-18 | Encrypted, versioned dumps compared with the anchor on restore | Cost and storage location (Q-7) | **Encrypted dumps + anchor check before reopening** | Q-7, D5 | No (before real data: yes, see D12) |
| D11 | Rollback strategy | §6 | A forward fix only; or a down-migration plus restore | §6 | **Non-symmetric M1 downgrade (APPROVED 2026-11-26):** restore function bodies and grants; leave ownership with `atlas_owner`. Stage 2 forward fix plus verified backup recovery | D10 (minimum pre-migration backup required) | Yes (G-0; M1 rollback) |
| D12 | Acceptance before real pilot data | G2 | §7 list | — | **All of §7 "before real data"** | D1–D4, D10 | **Yes**, for G2 data |
| D13 | Appoint an independent human reviewer | Q-3, D-6 | Appoint someone; or postpone verification | Without one, nothing can be `verified` | **Appoint** before G2 reviews start; ideally someone other than the database operator | — | Blocks verification, not engineering |

Products, providers and budget are not chosen here (Q-7).

## 2. Staged implementation

Sizes: **S** ≈ 1–2 engineering days, **M** ≈ 3–5, **L** ≈ 6–10. They assume one engineer familiar
with the code, and exclude owner review time. They are rough.

### Stage 0: owner decisions (no code)

- D1–D4, D6–D8 and D11 are approved and recorded in `PRODUCT_DECISIONS.md` §§5–7; D7 and D11 were approved in §6, and D1–D4, D6 and D8 in §7.
- **Gate G-0: SATISFIED (2026-11-26).** This does not waive G-1: Stage 1 still needs owner approval for merge, a recorded human review and green CI.

### Stage 1: database least privilege and non-identity-dependent procedures (L) (R-1)

**Tasks**

1. **Bootstrap.** Superuser, operator-run, idempotent, never part of a migration (R-2, C-1, C-6,
   C-9).
   - **Where it runs:**
     - one bootstrap SQL file runs automatically on fresh volumes through the PostgreSQL init
       directory;
     - on an existing volume, the operator runs it per database with
       `docker compose exec db psql -U "$POSTGRES_USER" …`;
     - no application command provisions roles, and no superuser secret enters the application
       environment.
   - **Roles and settings:**
     - create `atlas_owner` (NOLOGIN), `atlas_migrator`, `atlas_api`, `atlas_curators` and
       `atlas_reviewers`, plus the fictional development principals (D3) in development only;
     - `GRANT atlas_owner TO atlas_migrator WITH INHERIT FALSE, SET TRUE` (C-4);
     - `ALTER ROLE atlas_api SET search_path = api`, plus `default_transaction_read_only` and
       `statement_timeout`. These need the superuser, not M1.
   - **Database ACLs:**
     - on every database in the cluster (`atlas`, `atlas_test`, `postgres`, and also `template1`,
       which grants PUBLIC CONNECT today), revoke PUBLIC `CONNECT` and `TEMP`;
     - then `GRANT CONNECT` back only to the roles that need it;
     - `GRANT CREATE ON DATABASE` to `atlas_owner` (needed to create schema `api`; TESTED
       2026-11-26).
   - **Schema `public`:** `ALTER SCHEMA public OWNER TO atlas_owner`, then
     `REVOKE ALL ON SCHEMA public FROM PUBLIC`.
   - **Existing volumes only:** transfer ownership of every table, view and function in `public`
     (including `alembic_version`) to `atlas_owner`. This does nothing on a fresh volume.
   - **Passwords:** the migrator and API passwords come from separate Compose secret files (D8),
     never from the repository. The exact init wrapper that reads them is an implementation
     detail and must be tested.
   - **`pg_hba.conf`:** a custom file with no `trust` lines (C-7, D8). Tested on 2026-11-26: init
     scripts still ran, `pg_isready` passed, and `exec` without a password was refused.
2. **Migration M1 `sec01a_least_privilege`.** Runs as `atlas_migrator` after
   `SET ROLE atlas_owner`, and refuses to run if the roles are missing. It does **not** transfer
   ownership (R-2). It:
   - revokes PUBLIC `EXECUTE` on every existing function, and sets
     `ALTER DEFAULT PRIVILEGES FOR ROLE atlas_owner REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC`
     (C-10);
   - creates schema `api` with a same-name view for each table the API reads. There is **no**
     view for `ingestion_runs` or `alembic_version` (R-7). Each view exposes every ORM-mapped
     column, has an explicit `GRANT SELECT` to `atlas_api`, and is owned by `atlas_owner`;
   - makes `api.evidence` return `source_url` unchanged when it starts with `http://` or
     `https://`, and `null` otherwise (SEC-03, D7).
3. **Triggers and guards** (R-3, C-5).
   - Every trigger function stays `SECURITY INVOKER`, with
     `SET search_path = pg_catalog, public, pg_temp` and schema-qualified names
     (`CREATE OR REPLACE FUNCTION`).
   - `atlas_guard_evidence` allows a status change only when `current_user = 'atlas_owner'`,
     with no `pg_trigger_depth()` test.
   - Add `BEFORE TRUNCATE` and `BEFORE DELETE` guards (Arch §3.2).
4. **Option A entry procedures** (R-1, D4).
   - All are `SECURITY DEFINER`, owned by `atlas_owner`, with the pinned `search_path` and
     qualified names:
     - per-record import procedures;
     - opening and closing an ingestion run;
     - review recording, with today's transition matrix, `from_status` check and typed text, and
       `last_verified_at` stamping inside the procedure;
     - classification recording, with today's checks.
   - EXECUTE is granted to the approved group roles only, never to PUBLIC or `atlas_api`.
   - The Python importer, run recorder, review and classify code call these procedures in place
     of direct table writes, and keep their validation, savepoints and issue reporting.
5. **SEC-03 API compatibility** (R-6).
   - `EvidenceOut.source_url` becomes `str | None`, and `linkable_url` accepts `None`.
   - The frontend `Evidence.source_url` type becomes `string | null`.
   - The tests that expect `fixture://` in `source_url` are updated to the approved behaviour.
6. **Compose.**
   - A `migrate` one-shot service runs Alembic and then the reference seed under `atlas_owner`
     (R-8). The backend waits for it to finish.
   - `backend` gets only the `atlas_api` URL, from a secret file.
   - `backend/Dockerfile:20` runs `uvicorn` only.
   - The db service uses `POSTGRES_PASSWORD_FILE` instead of a plaintext variable (D8).
   - No host port for `backend` in pilot mode is a Stage 3 concern (DEP-3).
7. **`migrations/env.py`:** `SET ROLE atlas_owner` before any DDL (C-1, C-10).
8. **CLI.** It keeps the legacy development login only in local development until Stage 2 (D3),
   and now calls the Option A procedures. This is a documented temporary gap: it is not
   authenticated identity and can't be used to claim two-person verification.
9. **CI.** A new job, `backend-roles`, runs on a fresh database:
   - it runs the bootstrap and migrates as the migrator;
   - it runs the DB-* tests and the API tests as the real roles, using one connection per role;
   - the existing superuser harness stays for replica-mode fixtures.
10. **Docs.**
    - DEVELOPMENT.md: roles, and provisioning an existing volume.
    - VERIFICATION_WORKFLOW §4 once the procedure stamps `last_verified_at`.

**Other details**

- **Files likely to change:**
  - `infra/postgres/init/` (bootstrap SQL and its wrapper), a custom `pg_hba.conf`;
  - `docker-compose.yml`, `.env.example`, `backend/Dockerfile`;
  - `backend/migrations/env.py` and a new M1 migration;
  - `backend/app/config.py`, `backend/app/db.py`;
  - `backend/app/ingestion/{importer,runs,review,__main__}.py`;
  - `backend/app/api/v1/schemas.py`, `frontend/src/lib/api-core.ts`;
  - `.github/workflows/backend.yml`, `.github/workflows/docker.yml` (CI secrets generated at run
    time);
  - new `backend/tests/security/` tests, and the existing tests affected by SEC-03 and by the
    procedures;
  - `docs/DEVELOPMENT.md`, `docs/VERIFICATION_WORKFLOW.md`.

  `backend/app/models.py`: no metadata change (C-8).
- **Risks:**
  - import transaction semantics must survive in the procedures;
  - a `SECURITY DEFINER` mistake grants too much;
  - views must match the ORM columns exactly;
  - downgrade tests pass through M1, so M1's downgrade must drop the views before older
    downgrades run;
  - the existing user volume needs the operator bootstrap step first (the user stack is at
    migration `31b1317163eb`; VERIFIED, read-only).
- **Acceptance (R-5):**
  - DB-1 to DB-13, API-4, API-5, DEP-1 and DEP-2 pass in CI;
  - every existing backend test passes (404 at the last code commit, on CI for `8692a0c`);
  - frontend tests pass;
  - the route check passes in vi and en.
- **Rollback:** §6.

### Stage 2: authenticated human identity and two-person verification (L)

**Tasks**

1. A migration adds:
   - `principals` and `principal_role_events`;
   - `created_by` on `evidence` and `financial_statements`;
   - `reviewer_id`/`curator_id`/`identity_assurance` on `verification_reviews`;
   - `classification_requests`;
   - `security_audit_log` (hash chain).
2. Identity in the procedures (R-1: the procedures themselves arrive in Stage 1):
   - import procedures set `created_by` from `session_user`;
   - the review procedure takes the reviewer from `session_user` and the curator from
     `evidence.created_by`, and refuses equality;
   - classification becomes `atlas_request_classification` / `atlas_approve_classification`;
   - every procedure refuses callers that aren't active principals, and appends to the audit log.
3. Person-role tooling: `python -m app.ops person add|revoke|list`, owner only.
   - It creates `p_<id>` NOINHERIT, adds membership (see C-3: `WITH INHERIT TRUE, SET FALSE`), and writes the `principals` and audit rows.
4. CLI:
   - `import`, `review` and `classify` connect as the **person's own** credential (a prompt or a
     certificate);
   - the `--curator`/`--reviewer` flags are removed;
   - a `classify request` / `classify approve` pair.
5. Remove the typed `--curator`/`--reviewer` inputs. The direct table writes in
   `app/ingestion/review.py` are already replaced by procedure calls in Stage 1 (R-1).
6. Docs: VERIFICATION_WORKFLOW §1, §5 and §8a; G2_PILOT_RUNBOOK §3 and §4 (commands).

**Other details**

- Files likely to change: `backend/app/ingestion/{__main__,review,importer,runs}.py`,
  `backend/app/models.py`, a new migration, new `backend/app/ops/`, and tests
  (`test_verification.py`, `test_classification.py`, `test_ingestion.py` adapt to procedures).
- Risks:
  - **The largest behaviour change**: the import transaction semantics have to survive in
    procedures;
  - legacy reviews with typed names (§4);
  - test fixtures that use replica mode need a superuser test harness separate from the role tests.
- Acceptance: ID-1..ID-7 and AUD-1/AUD-2 pass; a two-login end-to-end run on the fictional
  fixture.
- Rollback: §6.

### Stage 3: private pilot access (M, plus hosting)

**Tasks**

1. VPN with per-person device keys.
2. Reverse proxy: TLS, OIDC sign-in, rate limits.
3. Pilot-mode API header check (Arch §7).
4. SEC-09 docs off.
5. `pg_hba`: `hostssl` for `p_*` from the VPN range only; `atlas_api` and `atlas_migrator` from the
   Docker network only.
6. `idle_session_timeout` and connection limits.
7. Log shipping off the host.

**Other details**

- Files likely to change: `docker-compose.yml` (a pilot override file), the proxy config (new),
  `backend/app/main.py` (pilot-mode middleware), `infra/postgres/` (`pg_hba`), docs.
- Dependencies: **Q-7** (hosting), D6, D8.
- Acceptance: API-1..API-3, DEP-3..DEP-6.
- Rollback: take the pilot host off the network. Local mode is unaffected.

### Stage 4: additional hardening (S–M)

- SEC-04 (`safeHref` on the website).
- SEC-05 (headers).
- SEC-06 (SHA/digest pinning, Dependabot).
- SEC-07 branch protection is approved under D7 and is an immediate repository-settings action, not deferred to Stage 4. The operational setting change is still pending. **Update 2026-12-13 (R-10):** protection verified read-only; required status checks not yet configured; enablement date UNVERIFIED.
- The DDL event trigger (AUD-3).
- The daily anchor job (AUD-4).
- Image scanning in CI.
- Acceptance: DEP-7, AUD-3, AUD-4, and the route check asserts the headers.

## 3. Migration plan

| Step | Migration | Data effect | Reversible? |
| --- | --- | --- | --- |
| M1 | `sec01a_least_privilege` (Stage 1) | None (ownership, grants, function bodies, views, guards) | Intentionally non-symmetric: down restores old function bodies and grants, and leaves ownership with `atlas_owner`; no ownership transfer back to the bootstrap superuser (D11, C-2) |
| M2 | `sec01a_identity` (Stage 2) | Adds nullable columns and new tables; backfills `identity_assurance='typed_name'` on existing reviews; `created_by = NULL` on existing evidence and statements | Down drops the new objects, **refuses** if authenticated reviews exist (like `test_downgrade_refuses_to_discard_review_history`) |
| M3 | `sec01a_audit_ddl` (Stage 4) | Event trigger (needs the bootstrap superuser) | Yes |

**Ordering.** Every migration runs as `atlas_migrator` → `SET ROLE atlas_owner` (see C-1). Exceptions are the
role provisioning (bootstrap superuser, once) and M3 (superuser, event triggers). The bootstrap is not a
migration: on an existing volume it runs before M1 and does the ownership transfer (R-2). The migration
completes before the backend starts (`service_completed_successfully`).

## 4. Backward compatibility

- **API responses:** view column names remain unchanged. Exception (SEC-03, D7, approved
  2026-11-26): non-HTTP(S) `source_url` becomes `null`. HTTP(S) source URLs remain unchanged.
  API-4 must prove that local/non-HTTP(S) paths are never exposed. The OpenAPI type of
  `source_url` becomes nullable, and the frontend type follows (R-6).
- **Existing data:**
  - `main` holds no real reviews: 0 real companies; the user stack is empty (VERIFIED, read-only).
  - Legacy typed-name reviews, if any, keep their text and are labelled `typed_name`.
  - Legacy evidence with `created_by = NULL` **can't be newly verified** until it is re-imported by
    an authenticated curator. That is deliberate (Arch §4.4).
- **CLI:** `--curator`/`--reviewer` disappear in Stage 2 (a breaking change for operators; the
  docs update in the same PR).
- **Tests:**
  - The existing 404 tests run under a superuser test harness, because the fixtures use replica
    mode.
  - A new role-test harness runs as the real roles.
  - The existing tests that insert raw SQL reviews (`test_raw_sql_review_is_held_to_the_same_rules`)
    move to calling procedures.
- **Local development:** `.env.example` gains per-process URLs. An existing volume is
  provisioned by the operator using the idempotent bootstrap SQL file and bootstrap-superuser
  connection (C-6); no application command provisions roles. Never `docker compose down -v`
  on someone's stack.

## 5. Test matrix (all PROPOSED, none run)

Automation locations:
- `backend/tests/security/test_roles.py` (DB-*): runs on a fresh database with the real roles.
- `backend/tests/security/test_identity.py` (ID-*).
- `backend/tests/test_api.py` plus `frontend/scripts/check-routes.mjs` (API-*).
- `.github/workflows/backend.yml` job `backend-roles`, plus a pilot smoke script (DEP-*).
- `backend/tests/security/test_audit.py` plus the `app.ops integrity` command (AUD-*).

### 5.1 Database (DB)

| ID | Scenario | Setup | Action | Expected | Property proven |
| --- | --- | --- | --- | --- | --- |
| DB-1 | API attributes | Provisioned roles | Read `pg_roles` for `atlas_api` | `rolsuper`, `rolcreaterole`, `rolcreatedb`, `rolbypassrls` false; not a member of any role | API is not privileged |
| DB-2 | API writes | Connect as `atlas_api` | `INSERT`, `UPDATE`, `DELETE` on `evidence` and every table | `permission denied` (or a read-only transaction error) | Read-only API (TM T-16) |
| DB-3 | API and DDL | `atlas_api` | `TRUNCATE`, `ALTER TABLE … DISABLE TRIGGER`, `CREATE TABLE`, `CREATE TEMP TABLE` | All refused | No DDL, no TEMP |
| DB-4 | Replication role | `atlas_api`, a person role | `SET session_replication_role = replica` | `permission denied to set parameter` | T-13 (already TESTED as P1 for a non-superuser) |
| DB-5 | Shadowing | A person role (curator) | `CREATE TEMP TABLE evidence…`, then request a classification citing another company's evidence | TEMP refused; and with TEMP granted in a variant, the procedure still refuses (qualified names) | T-14 (regression for P6e) |
| DB-6 | Depth-2 bypass | A person role (reviewer) | P5 script | `permission denied for table evidence` (no UPDATE); in a variant with TEMP and UPDATE granted, the guard still refuses (`current_user` ≠ owner) | T-10 (regression for P5) |
| DB-7 | Curator sets verified | Curator role | Call the import procedure with `verification_status='verified'`; direct `UPDATE` | Refused | Evidence starts unverified |
| DB-8 | History is immutable | Curator and reviewer roles | `UPDATE`/`DELETE`/`TRUNCATE` on `verification_reviews`, `company_classifications`, `financial_*`, `security_audit_log` | Refused (privilege), and the guards refuse even for the owner without `DISABLE TRIGGER` | T-11 |
| DB-9 | Evidence deletion | All runtime roles | `DELETE FROM evidence` | Refused | Regression for P11 |
| DB-10 | Trigger disable | All non-owner roles | `ALTER TABLE evidence DISABLE TRIGGER evidence_guard` | `must be owner` | T-12 (P8 TESTED for a non-owner) |
| DB-11 | Parameter grants | — | Query `pg_parameter_acl` | No grant on `session_replication_role` | T-13 |
| DB-12 | Display forgery | Any runtime role | `UPDATE companies SET last_verified_at = now()` | Refused; only the review procedure stamps it | T-22 |
| DB-13 | Ownership and inheritance | — | Every table, view and function owned by `atlas_owner`; `atlas_migrator` NOINHERIT; person roles NOINHERIT; no runtime role is a member of `atlas_owner` (see C-3, C-10) | Assertions pass | No silent escalation through membership |

### 5.2 Identity (ID)

| ID | Scenario | Setup | Action | Expected | Property proven |
| --- | --- | --- | --- | --- | --- |
| ID-1 | Self-approval | `p_a` curates evidence E | `p_a` calls `atlas_record_review(E, …, 'verified')` | Refused ("reviewer is the curator") | T-1 |
| ID-2 | Two strings, one user | `p_a` | Any attempt to pass names (the procedure has no name argument); the old CLI flags | Signature error / unknown flag | String names aren't identity (SEC-10) |
| ID-3 | Impersonation | `p_a` | `SET ROLE p_b`, then review | `permission denied to set role` (no membership) | T-2 |
| ID-4 | Intended flow | `p_a` curates, `p_b` reviews | Import, then review `verified` | Status `verified`; the review row has `curator_id = a`, `reviewer_id = b`; the audit row is chained | Two-person flow works |
| ID-5 | Revoked reviewer | `p_b` revoked | `p_b` connects / calls | Connection refused (NOLOGIN), or the procedure refuses if still connected | T-5, T-7 |
| ID-6 | Replay and duplicate | After ID-4 | Repeat the same call | Refused (`from_status` mismatch); history unchanged | T-3, T-8 |
| ID-7 | Race | Two reviewers, two connections | Both decide E at the same moment | Exactly one succeeds; the other fails on `from_status` | T-9 |

### 5.3 API (API)

| ID | Scenario | Setup | Action | Expected | Property proven |
| --- | --- | --- | --- | --- | --- |
| API-1 | Unauthenticated, pilot mode | `APP_ENV=pilot` | Request without the proxy identity header, or from a non-proxy address | 401 | SEC-02 defence in depth |
| API-2 | Through the proxy | Proxy stack | No session → redirect to the IdP; a disallowed account → 403 | As stated | T-20 |
| API-3 | Revoked session | Proxy stack | The IdP account is disabled mid-session | Next request denied | T-4/T-5 at the web tier |
| API-4 | No local or non-HTTP(S) paths | Fixtures with `file://`, relative and other non-HTTP(S) URLs, plus a valid HTTPS URL | `GET /companies/{id}/evidence` | Non-HTTP(S) `source_url` is `null`; valid HTTPS URL is preserved exactly | SEC-03 / T-21; D7 approved |
| API-5 | No curator operations | — | OpenAPI lists only `GET`; `atlas_api` has no EXECUTE on any procedure | As stated | Read-only by construction |

### 5.4 Deployment (DEP)

| ID | Scenario | Setup | Action | Expected | Property proven |
| --- | --- | --- | --- | --- | --- |
| DEP-1 | Secret separation | The Compose stack | `docker inspect backend`; read the backend's secret files | Only the `atlas_api` credential; no migrator or superuser secret | T-15, T-16, T-24 |
| DEP-2 | Migrations first | A fresh volume | `docker compose up` | `migrate` exits 0 before `backend` starts; the backend does not run Alembic | TB6 |
| DEP-3 | Backend not exposed | Pilot override | Port scan from the VPN and the host LAN | Only the proxy port answers | T-20 |
| DEP-4 | TLS and authentication enforced | Pilot | HTTP (not HTTPS), and HTTPS without a session | Redirected or denied | SEC-02 |
| DEP-5 | No secrets in logs | Start plus failing DB | Grep all container logs for passwords and URLs | None | T-24 |
| DEP-6 | Restore check | A backup taken, then reviews added | Restore the old backup; run the integrity check against the anchor | The check reports the anchor mismatch | T-18 |
| DEP-7 | Pinned supply chain | — | Lint the workflows and Dockerfiles for non-SHA/non-digest refs | None | T-23 |

### 5.5 Audit (AUD)

| ID | Scenario | Setup | Action | Expected | Property proven |
| --- | --- | --- | --- | --- | --- |
| AUD-1 | Hash chain | After ID-4 | Recompute the chain | Matches | T-19 |
| AUD-2 | Tamper detection | A superuser test harness | Change one audit row, or set a status with replica mode (P5/P9 style) | The integrity check fails, naming the row | T-10/T-12/T-17 detection |
| AUD-3 | DDL logged | Owner | `ALTER TABLE … DISABLE TRIGGER` | An audit row and a server log line | T-12 |
| AUD-4 | Anchor | Daily job | Export; compare | The digest matches the database | T-17/T-18 |

## 6. Rollback plan

| Stage | Rollback |
| --- | --- |
| 1 | (R-4, D11) Stop the backend. Run `alembic downgrade 5c1f0a2b7e44` through the `migrate` job, as `atlas_migrator` → `SET ROLE atlas_owner`. It drops the Option A procedures, the `api` views and schema objects, and the TRUNCATE/DELETE guards. It restores the previous trigger-function bodies and grants, including PUBLIC EXECUTE as before. **Ownership stays with `atlas_owner`**; nothing is transferred back to the bootstrap superuser (a manual superuser action, if ever needed, is not part of the downgrade). Revert the application code and Compose in the same change. Bootstrap ACLs and roles may stay, or a superuser may revert them by hand. Re-run the integrity check and record it. If the downgrade fails, do nothing destructive: restore the verified pre-migration backup into a fresh environment. Data is untouched. |
| 2 | Forward fix preferred. A down-migration refuses if authenticated reviews exist. Otherwise restore the pre-migration backup taken in the deployment runbook, then re-run the integrity check. |
| 3 | Take the pilot host off the VPN. Local mode keeps working. |
| 4 | Revert the individual changes. Branch protection is the owner's setting. |

Before **every** migration stage on any database with data: a verified pre-migration backup and a
recorded integrity-check result (D11, R-4). The broader backup, retention and external-anchor
policy (D10) remains an open decision.

## 7. Acceptance criteria

**Before real pilot data (G2)**
- D1–D4, D8, D10 and D12 decided.
- Stages 1 and 2 merged, with DB-*, ID-*, API-4, API-5, DEP-1, DEP-2, AUD-1 and AUD-2 green in CI.
- An independent reviewer appointed (D13, Q-3).
- A human review recorded on each SEC-01A PR (AU-6). AI review does not count.

**Before remote testers**
- All of the above, plus Stage 3: API-1..API-3, DEP-3..DEP-6.
- Q-7 decided.

**Before public launch**
- Out of scope (Arch §6.3).
- Needs G1.

## 8. Dependencies

- Q-3: the reviewer.
- Q-7: hosting.
- G1: public display.
- WS4-4-D7: two people per classification, enforced by Stage 2.
- EX-2: the review tool is local only, and is kept.
- The role-test harness depends on Stage 1.
- Stage 2 depends on Stage 1.
- Stage 3 depends on Stages 1–2 and Q-7.

## 9. Explicit approval gates

| Gate | Before | Approver |
| --- | --- | --- |
| G-0 | Any SEC-01A code | **SATISFIED 2026-11-26:** D1–D4, D6–D8 and D11 approved and recorded (§5–7, C-13) |
| G-1 | Merge Stage 1 | Owner + a recorded human review + green CI |
| G-2 | Merge Stage 2 | The same |
| G-3 | Load Company 1–5 real data | Owner: §7 "before real data" met |
| G-4 | Remote access | Owner: Stage 3 accepted, Q-7 decided |

Approving this document is **not** approval of any gate.
