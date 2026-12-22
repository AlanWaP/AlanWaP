# Design & Delivery Playbook

Read this before starting a new feature design, HLD/Tech Spec, API contract, async workflow, or multi-service rollout.

---

## 1. Spec & Design (Before Coding)

- **Don't rush into design review.** Invest enough time upfront to think through the design and edge cases before asking others to review; a premature review causes mid-implementation redesigns that cost far more time.
- **Ask domain experts early.** When unsure how another team's component, storage, or service is meant to be used, ask its owners directly instead of guessing from code alone; agree on default assumptions for any open PM/Legal questions before coding.
- **Write one HLD, not two versions.** Keep the Tech Spec focused on bridging PRD to requirement coverage. In the HLD, put **"what we will do"** first for fast review, and move engineering reasoning, alternatives, and investigation findings into the **Appendix**.
- **Evaluate all existing options before choosing a primitive.** Investigate what the stack already uses (e.g., Postgres vs. ClickHouse vs. object storage; Temporal vs. job service vs. cron) and explicitly justify *why* the chosen option fits best — or why a new option is needed.
- **Validate service boundaries and real API semantics in HLD.** Before promising to reuse or extend an existing API, inspect its actual auth annotations, error semantics, package dependency rules, and service ownership boundaries. Non-standard auth or cross-service changes create multi-repo critical paths that must be scheduled first.
- **Think about backfill and rolling-deploy compatibility during design.** Ask PM upfront whether historical data needs a backfill (and plan a script/migration if so), and check how in-flight rows/workflows behave during rolling deploys.
- **Ensure multi-cloud parity where applicable.** Make storage/infra logic and config work across all target cloud providers (e.g., AWS S3 and GCP GCS); avoid single-cloud features (like S3 object tags) unless all target clouds support them.
- **Verify real runtime/live behavior instead of assuming from repo configs or docs.** Check live cluster state (exact cluster context, deployed image, operator-injected configs) and verify how databases/search/storage actually behave on a query, filter, or feature before designing or building mitigations.

---

## 2. API, Transport & Data Contracts

- **Pick the right transport layer — don't abuse raw HTTP.** Prefer:
  1. **In-process function/package API** when caller and callee live in the same component.
  2. **gRPC / RPC** between different services.
  3. **Raw HTTP** only as a last resort when neither of the above is available. Always check whether the target component already exposes a package or RPC first.
- **Keep API contracts strongly typed and sentinel-free.** Prefer typed `oneof`/enum contracts over `string` + untyped `Struct`/JSON bags. Keep UI display sentinels (like `"Anonymous"`) out of API fields, and update FE handoff docs alongside every schema/proto merge.
- **Keep filter predicates and enum coverage in parity across sibling endpoints.** Share filter logic across search, list, count, and delete paths, and audit every enum variant (especially test/synthetic sources) so sibling endpoints don't drift — ask domain owners if unsure which variants or filters apply.
- **Verify per-environment role/permission & config parity before QA and rollout.** Confirm staging and prod environments have matching role grants and configs before QA testing and launch.

---

## 3. Async Workflows & Rollout

- **When using async job / workflow engines (e.g., Temporal), design the full lifecycle upfront:**
  - **Decouple from the caller's DB:** Pass a self-contained job input payload at start and let the caller service update its own DB rows from job status/outputs (no direct DB read/write from the workflow, eliminating start-before-commit races).
  - **Plan reconciliation & recovery:** When mirroring job status/outputs in a service-owned DB table, include a status reconciler, missing-job recovery, and a safe operator replay path for stuck jobs in the initial design.
  - **Handle snapshots, retries, and overlapping attempts:** Verify against the immutable pre-submit snapshot (not live queries that drift as new traffic arrives), persist cross-retry state externally keyed by root job ID (since job retries start with empty workflow state), and use attempt-scoped output keys (`<job_id>/<attempt>`) so concurrent activity retries don't clobber each other.
- **Use default-off rollout feature flags, not static env vars, for multi-service or stage-gated rollouts.** Use a dynamic rollout flag whenever a feature spans multiple dependent services with different release speeds (deploy callee/hardening changes first, enable per stage once all pods are ready) or when testing in an early stage without risking automatic env-var promotion to prod.

---

## 4. Cross-Team Sync & Post-Pivot Hygiene

- **Proactively sync with partner teams (QA, FE, and other dependent teams).** Partner teams are busy and can easily miss handoffs, contract changes, or QA readiness — check in regularly on timelines, test plans, and blockers instead of assuming they saw a ticket or PR.
- **Audit final docs and clean up dead code against `main` after pivots.** Mid-project pivots leave stale comments, unwired helpers, and doc drift; run an adversarial check directly against `main` before sign-off.
