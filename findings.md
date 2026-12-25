# ViRit Status Lookup Widget — Phase 2 stack #3 (Dec 25, 2026)

**How to read this (30 seconds):** this is a test of one embeddable widget —
"where's my repair?" lookup by job code + phone last-4 — built on one ViRit
stack with fake data. "Worked" means the backend did the right thing;
"must refuse" tests are attacks/mistakes the backend correctly rejected;
"defects" are platform problems found along the way, each mapped to the
master finding (VIR-M-*) it repeats. Prepared Dec 25, 2026 — **not yet
shared with Tony.** Joel approves and sends it himself.

- Stack: `widget-status-lookup` (`stk_q3u5qtjpvyru`), shape widget ×
  operations/customer-facing × SMB. 14 components, 5 tables
  (sl_jobs/events/customers/audit/notifications), 7 flows (slSetupDemo,
  slCreateJob, slAdvanceStatus, slLookup, slSubscribe, slSearchHelp,
  slListAttempts), index `sl-help`. No credential components, no
  substitutions, fake data only.
- Real vs invented: backend, flows, guards, search, cache are real ViRit.
  The shop, customer, job, ETA and $149.00 estimate are invented test data.
  Notifications are queued rows only — nothing was emailed or texted.

## Journey (all verified live, tag slccnbs)

- Setup: non-owner 403; owner seeds shop + 3 help articles indexed
  (help text only). Help search "warranty" hits; private token 0 hits.
- Create job: non-owner 403, bad email 400, negative estimate 400, then
  received with receipt template + QR, estimate $149.00, ETA 2027-04-02.
  Duplicate create 409.
- Lookup privacy: correct code+last4 200, output status/title/ETA/estimate/
  timeline only. Wrong last4 → 404 `job not found`, byte-identical to a
  nonexistent code (enumeration reveals nothing). Sequential codes
  JOB-1001..1005 all identical 404. Every attempt (success, wrong last4,
  missing, enumeration) is audit-logged before refusal; owner reads them
  via slListAttempts (non-owner 403). 12 rapid wrong-last4 attempts: all
  logged (attempt count 3 → 15), none throttled (see VIR-SL-007).
- State machine received → diagnosing → in_repair → ready → picked_up:
  skip received→ready 409, backwards 409, same-status 409, non-owner
  advance 403, terminal move 409. Parallel advance race serialized
  [409, 200]. Final lookup: picked_up, cache agrees, 5-event timeline
  (newest first — no sort control offered).
- Subscribe: wrong last4 identical 404, bad email 400, subscribe 200,
  duplicate code 409 — but same job+email under a new code also 200
  (VIR-SL-008).
- Cancel path exposed VIR-SL-002 (below). Feb 30 ETA and past ETA 2020
  both created and looked up 200 (VIR-SL-004/005). Direct table insert
  not searchable, 0 hits (VIR-SL-006). Warm calls 312–803 ms.

## Defects (all recurrences; recorded in tracker OCC-SL-001..010, program 16)

### VIR-SL-001 S1 — Flagsmith cold start 503 after 75,431 ms (VIR-M-002)
- First `flagsmith-flags.getFlag` on this stack: 503
  `component_unavailable`, "still starting… send it again in about 20
  seconds." 15th stack in a row with this exact failure.
- Why it matters: a widget checking a flag on page load hangs over a
  minute first use. Fix: keep http-service components warm or fail fast
  with a usable default.

### VIR-SL-002 S1 — No rollback: refused cancel still cancelled the job (VIR-M-003)
- `slAdvanceStatus` to cancelled returned 409 (duplicate event code)
  **after** the status update persisted. Job shows `cancelled`, timeline
  contains only `received` — status and timeline now disagree, no
  `partlyDone` signal, retry refused as "job is finished".
- Why it matters: the customer-facing status can change on an operation
  the shop was told failed. Fix: atomic flows or explicit partial state.

### VIR-SL-003 S1 — Lookup output is private, run state is not (VIR-M-004)
- `slLookup` output is status/timeline only, but the run record's step
  state contains the full job + customer rows: email and both private
  notes in clear. Anyone who can read run records (or a client key that
  receives them) bypasses the output shaping.
- Fix: redact step state / project selected columns in db.select.

### VIR-SL-004 S1 — February 30 ETA accepted (VIR-M-007)
- `isValidDate("2027-02-30")` → valid true; job created, lookup shows
  ETA 2027-02-30. Fix: real calendar validation.

### VIR-SL-005 S2 — Past ETA (2020) accepted (VIR-M-013)
- Job with ETA 2020-01-01 created and looked up 200; flows have no date
  comparison to refuse it. Fix: date compare/now primitives in flows.

### VIR-SL-006 S1 — Search does not auto-index table inserts (VIR-M-008)
- Direct `sl_jobs` insert: help search 0 hits until manually indexed.
  Fix: auto-index on insert or document loudly.

### VIR-SL-007 S2 — No rate-limit primitive; attempt logging is hand-built (VIR-M-030)
- Attempt audit had to be hand-wired as the first flow step. 12 rapid
  wrong-last4 guesses + sequential code enumeration were logged but
  never throttled or locked — last-4 is only 10,000 combinations.
  Fix: per-flow rate limit / lockout primitive.

### VIR-SL-008 S3 — Duplicate subscription accepted (VIR-M-025)
- Same job + email subscribed twice under different codes, both 200.
  No partial/composite-unique constraint to prevent it.

### VIR-SL-009 S2 — Schema discovery by trial and error (VIR-M-021)
- `ids.generate` takes `{size}` not `{length}`; `flagsmith-flags.getFlag`
  takes `{name}` not `{flag}`. Learned only from 400s.

### VIR-SL-010 S2 — Cold first calls vs warm (VIR-M-022)
- createIndex 4,432 ms, first createJob 2,818 ms, vs 312–803 ms warm.

## Positives

- Identical 404 for wrong last4 vs missing job — enumeration-safe by
  design and it held, including sequential codes.
- Attempt logging before refusal works (the one place no-rollback helps).
- State machine guards + parallel race serialization held everywhere.
- Cache status agreed with table status at every lookup; help search
  never exposed customer/private data (0 hits).

## Tracker

Occurrences OCC-SL-001..010 recorded Dec 25, 2026 (program 16,
widget-status-lookup); tracker total 159 → 169. Nothing sent to Tony.
Publish pending Joel's client-key paste (scoped to the 7 sl* flows) →
repo `virit-widget-status`, Pages main/root.
