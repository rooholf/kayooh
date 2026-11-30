# Roadmap Audit Report — Jambi Bike Rental Platform

**Run:** weekly `opencode-roadmap-audit` · 2026-11-30 · **Persona:** Technical Project Manager (AGENTS.md #6)
**Sources:** `gh issue list` (8 open issues), `gh pr list` (2 open PRs), `SRS_Jambi_Bike_Rental_Platform.md` v1.3 §12 (line 807) and §11.5 (line 801), `ISSUE_SKILL_MAP.md`, `docs/phase1_step5_step7_plan.md`.

## 1. Open issues and PRs (raw state)

**Open PRs (2):**

| # | Title | Base | Head | Notes |
|---|---|---|---|---|
| #95 | Done. | `main` | `opencode/issue85-20261117210023` | Claims "Closes #85"; #85 still OPEN → not merged/reconciled |
| #96 | Phase 1 done; Phase 2 via PR #95. | `main` | `opencode/schedule-f489eb-20261123103508` | Audit-report commit; targets `main` (promotion-only) |

**Open issues (8):** #44 (tracker), #85, #86, #87, #88, #89, #90, #91.

## 2. Progress per Phase 1 step (SRS §12)

All Phase 1 steps are **Done**. Issue #43 closed 2026-11-17 (PRs #68–#77 landed T-07/T-13/T-15/T-16 and Playwright specs), satisfying `ISSUE_SKILL_MAP.md` execution rule 6 (Phase 2 may start). Evidence: closed issues #6–#43; `apps/web/src/app/(admin)`, `(owner)`, `(renter)` route groups; `apps/staff/src/{db,sync,views}`.

| Step | Scope | Status | Evidence |
|---|---|---|---|
| 1 | `packages/db` schema/RLS/triggers/seed; T-02/T-08/T-11/T-12 | Done | #15 closed 2026-11-06; #42 (PR #49) |
| 2 | Identity, config, audit, error envelope, idempotency | Done | #29 (PR #30); #40 (PR #46); #41 (PR #47) |
| 3 | Inventory core FR-INV-01/02, FR-PRC-01, FR-PAY-02/03; T-01/T-04/T-09/T-10 | Done | #27, #16, #31, #34; T-01 concurrency green |
| 4 | FR-INV-03 jobs/sweeper; T-03 | Done | #17, #18; `modules/jobs/{queue,sweeper}.ts` |
| 5 | Staff PWA + rental lifecycle; T-07/T-15/T-16 | Done | #35–#39 (PRs #48/#51/#52/#56/#59); #43 closed |
| 6 | Catalog + renter site; T-13 | Done | #6–#10, #20–#22/#25/#26 closed; #10 T-13 closed |
| 7 | Owner dashboard (FR-REP-01 P1) + admin console | Done | #11–#13 closed; admin console PR #60; #64 (PR #65) |

Phase 2 (steps 8–10) has started: issues #85–#89 open.

## 3. Critical path and blocked items

- **#85** (Step 8, ledger + commission) and **#86** (Step 8, promotions) are the Phase 2 entry; can run in parallel but must sequence (promotions first or shared contracts PR) per #86 notes.
- **#87** (Step 9, statements + Tuesday payouts) is blocked by #85 (`ledger_entries` + posting); additionally gated by **G-01** (Xendit Disbursement API sandbox check) before merge.
- **#88** (Step 9, disputes) is blocked by #87 (`payouts.paid_at`).
- **#89** (QA plan E) blocked by #85+#86 for E.1–E.4; E.5–E.7 additionally by #87.
- **#90** (TBD business sign-off) does not block Phase 2 dev (config-driven) but blocks launch; `noshow.refund_policy` and `late.collection_method` must be signed off before #87 merges.
- **#91** (housekeeping: harden `opencode-roadmap-audit.yml`) low priority, Phase-2-relevant.
- Gate **G-03** legal review of renter personal data remains a launch gate (SRS §11.1, NFR-06).

## 4. Stalled items with unblocking proposal

1. **PR #95 (and issue #85) — mis-targeted / not reconciled.** PR #95 targets `main` (promotion-only per AGENTS.md §8) and declares "Closes #85", yet #85 remains OPEN and #95 is OPEN. Proposal: retarget PR #95 to `staging`; run NFR-09 gates (lint, `tsc --noEmit`, Vitest vs `kayooh_test`, coverage ≥90% on `modules/ledger`); only then close #85. If already merged to `main`, apply the reconciliation rule (merge `main` → `staging`, fast-forward when possible) and log the exception in the PR body. Do not write to `main` directly.
2. **PR #96 — audit-report commit targeting `main`.** Same reconciliation issue; the report should land on `staging`. Proposal: retarget to `staging` (or fold into the next staging-bound PR) and remove any write-path from the audit workflow (see #91).
3. **#87 G-01 risk.** If the Xendit Disbursement API is not enabled, stop and escalate; do not substitute another gateway; CSV export fallback (FR-LED-04) remains the Phase 1 payout path.
4. **#90 sign-offs.** Assign owners/dates to each TBD row; prioritize `noshow.refund_policy` and `late.collection_method` before #87 merges.

## 5. Unresolved SRS §11.5 TBD decisions blocking launch

Per issue #90 and SRS §4/§11.5 (all implemented as config; seed values are FIXTURE, not policy):

- Rental rates & billing unit: `pricing_rules` weekday/weekend tiers, `pricing.billing_unit_minutes` (FIXTURE 60).
- Late fees: `late.fee_per_30min_idr` (20000), `late.grace_minutes` (15), `late.escalation_minutes`, `late.collection_method` (`payment_intent` vs `offline_cash`).
- Booking window: `booking.slot_minutes` (15), min/max duration (60/1440), `max_advance_days`/`min_lead_minutes` (7/0), `booking.max_quantity` (5), `booking.max_active_reservations_per_phone` (3, A-19).
- Penalty/claims: `penalty.lost_unit_idr` (4000000), `claims.owner_share_bps` (10000); no digital deposit (A-12).
- `noshow.refund_policy` (`full_refund` vs `retain_full`, FIXTURE `full_refund`, A-03) — highest risk (DP forfeiture).
- Remaining: `payments.min_charge_idr` (10000), `qr.voucher_ttl_seconds` (60), `reallocation.response_minutes` (30), `condition.min/max_photos` (1/8), `reports.repeat_fault_threshold/window_days` (3/90), `holidays` list, seed outlet lat/lng/hours.
- Additional launch gate: G-03 legal review (NFR-06).

## 6. ISSUE_SKILL_MAP.md staleness vs reality

The pointer doc is consistent with the execution rules; what moved since the prior audit (2026-11-16 report):
- **#43 closed** (2026-11-17) → Phase 1 now fully closed; Phase 2 boundary (rule 6) satisfied.
- **#85–#91 opened** (2026-11-17) → Phase 2 scope (ledger, promotions, statements/payouts, disputes, QA plan E, TBD sign-off, audit hardening) now tracked.
- **PRs #95, #96 opened targeting `main`** → violates AGENTS.md §8 (issue-fix PRs target `staging`); reconciliation required (see §4.1–4.2). The map's rule 6 ("exit list is whatever `gh issue list` shows open") holds; no hand-edited table to update.
- No new pivot-guardrail violations detected in open issue scopes (#85–#88 respect integer rupiah, append-only ledger, RLS, NEG-6 module boundaries).
