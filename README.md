# ViRit Status Lookup Widget — Phase 2 stack #3

Embeddable "where's my repair/order" widget for a small repair shop site, live
on one ViRit stack (`widget-status-lookup`): 14 components, 5 tables,
7 guarded flows. Shape: widget × operations/customer-facing × SMB. Fake data
only — no real repair, no email/SMS/push to real recipients.

**How to read the demo:** the page frames a fake repair-shop host site; the
dark card is the widget a business would embed. Run steps in order; green =
worked, red "must refuse" steps are supposed to fail (wrong phone digits,
skipping a status, moving a finished job). Status path:
received → diagnosing → in repair → ready → picked up. Lookup needs the job
code **plus** phone last-4; a wrong last-4 and a nonexistent code return the
identical "job not found", and every attempt is logged.

Journey: setup + help articles → create job → lookup → wrong-last4 refused →
skip refused → diagnosing → in repair → subscribe → ready → lookup timeline →
picked up → finished-job move refused → help search.

Findings: [findings.md](findings.md). Prepared Dec 25, 2026 —
**not yet shared with Tony.** Joel approves and sends it himself.
