# Roadmap Audit Report — Jambi Bike Rental Platform

**Run:** weekly `opencode-roadmap-audit` · 2026-12-14 · **Persona:** Technical Project Manager (AGENTS.md #6)
**Sources:** `gh issue list` (8 open issues, 0 open Phase-1 blockers), `gh pr list` (2 open PRs), `SRS_Jambi_Bike_Rental_Platform.md` v1.3 §12 (line 807) and §11.5, `ISSUE_SKILL_MAP.md` (pointer doc, 27 lines), previous report `.github/roadmap-audit-report.md` (2026-11-16 run), closed-issue history via `gh issue list --state closed`.

---

## 1. Open issues and PRs (raw state)

**Open PRs (2):**

| PR | Title | Base | Status | Evidence |
|---|---|---|---|---|
| #95 | "Done." — Step-8 ledger work (FR-LED-01/02) for #85 | `staging` | Open since 2026-11-17 (opened targeting `main`, re-pointed to `staging` 2026-12-07; §8 exception logged in PR body). `block-non-staging` check on `main` is FAILURE (run 44179485559, 2026-12-14) — historical check state from when it was main-targeted; `enforce-pr-base` on `staging` passed 2026-12-07 (run 44168621462). PR is mergeable; **stale: no merge activity in 3 weeks.** | PR #95 body, `gh pr checks 95` |
| #100 | docs(tpm): report-only directive for audit runs (#44, #91) | `staging` | Open; no checks reported on head branch yet. Content: one-line report-only directive in `.opencode/agents/tpm.md` + hardening notes for `opencode-roadmap-audit.yml`. Closes nothing by itself; addresses #91's prompt-side guardrail. | `gh pr view 100` |

**Open issues (8):**

| # | Title (abridged) | Persona label | Step (SRS §12) |
|---|---|---|---|
| #85 | [Step 8] Backend · FR-LED-01/02 · Ledger posting + commission rules engine (T-05) | Backend Specialist | 8 |
| #86 | [Step 8] Backend · FR-PRC-01.3 · Promotions engine — replace `PROMO_INVALID` placeholder (T-05) | Backend Specialist | 8 |
| #87 | [Step 9] Backend · FR-LED-03/04 · Weekly statements + Tuesday payouts (T-06) | Backend Specialist | 9 |
| #88 | [Step 9] Backend · FR-LED-05 · Dispute workflow | Backend Specialist | 9 |
| #89 | [Step 8/9] QA · Phase 2 plan E — T-05/T-06, ledger double-entry invariant, coverage gate extension | QA & SDET | 8/9 gate |
| #90 | [TBD] TPM · Business sign-off of SRS §4 config decisions before launch | TPM | Launch gate (§11.5) |
| #91 | [Housekeeping] TPM · Harden `opencode-roadmap-audit.yml` — read-only agent | TPM | n/a (CI hardening) |
| #44 | Roadmap Audit Tracker — weekly TPM status reports | TPM | n/a (tracker, automation-managed) |

**Changed since the 2026-11-16 audit (previous report listed only #43 + #44 open):**

- **#43 closed 2026-11-17** (QA gate plan D: T-07/T-13/T-15/T-16 remainder + Playwright specs) — closed via merged coverage-gate PR #77, T-14 PRs #68–#72, and offline round-trip PR #75. Phase 1 exit criterion of `ISSUE_SKILL_MAP.md` Execution Rule 6 ("every open Phase-1 issue is closed and green") is now satisfied.
- **#5, #6, #7 (FR-ID-04, FR-ID-05, SSE)** — closed/obsolete after the 1.1/1.2 pivot that deleted FR-ID-04/FR-ID-05 (see closed-issue history; pivot guardrails in `ISSUE_SKILL_MAP.md` rule 4). #8–#26, #28–#39, #40–#43, #64, #66–#67 all closed (Plan A–G execution, 2026-11-06 → 2026-11-17).
- New Phase-2 issues #85–#89 opened; new sign-off tracker #90; new CI-hardening issue #91; audit-PR #95 (opened by an automated run 2026-11-17, mis-targeted at `main`, re-pointed 2026-12-07 with §8 exception log in body).

---

## 2. Progress per SRS §12 step

| Step | Scope (SRS §12, line 807) | Status | Evidence |
|---|---|---|---|
| **1** | `packages/db` schema, RLS, triggers, seed; T-02/T-08/T-11/T-12 | **Done** | #15 closed; seed remainder #42 closed via PR #49 |
| **2** | Identity (guest checkout A-17), config store, audit, error envelope, idempotency | **Done** | #29 closed via PR #30; #40 (PR #46), #41 (PR #47), #42 (PR #49) |
| **3** | Inventory core FR-INV-01/02, FR-PRC-01 (no promos), FR-PAY-02/03; T-01/T-04/T-09/T-10 | **Done** | #27 (multi-bike + 50% DP, PR #27), #16 (webhook + refunds), #31 (quote/list/voucher), #33/#34 (quantity scaling); #17/#18 (jobs + health sync) |
| **4** | FR-INV-03 jobs + sweeper; T-03 | **Done** | PRs #1/#4 (BullMQ scaffold + sweeper) |
| **5** | Staff PWA + rental lifecycle FR-OFF-01, FR-RNT-01..05; T-07/T-15/T-16 | **Done** | Plan A: #35–#39 (PRs #59, #48, #51, #52, #56); pivot #28 (collateral at check-out) |
| **6** | Catalog + renter site FR-CAT-01/02, FR-REP-02, FR-NOT-01; T-13 | **Done** | #6–#10, #20–#26 closed; admin onboarding #9; notifications #8; T-13 e2e #10 |
| **7** | Owner dashboard FR-REP-01 P1 + admin console | **Done** | #11/#12/#13 closed; admin console PR #60; admin owners endpoint #64 (PR #65) |
| **QA gate (plan D)** | T-07/T-13/T-15/T-16 remainder, T-14 breadth, offline round-trip, coverage floor | **Done** | #43 closed 2026-11-17: PRs #68–#72 (T-14 A–D), #74/#75 (offline round-trip), #77 (coverage gate) |
| **8** | Ledger, commission rules, promotions (FR-LED-01/02, FR-PRC-01 promos); T-05 | **In progress** | #85 open — implementation exists in open PR #95 (`apps/api/src/modules/ledger/*`, migration `0009`, T-05 tests) but **unmerged for 3 weeks**; #86 open (`PROMO_INVALID` placeholder still in `modules/pricing`); #89 E.1–E.4 startable on #85 |
| **9** | Statements, payouts, disputes (FR-LED-03..05); T-06 | **Not started** | #87, #88 open; #89 E.5–E.7 blocked on them |
| **10** | Reports FR-REP-01 P2 | **Not started** | No issue filed yet |
| **11** | Phase 3: `feature.sister_outlets_enabled`, e-bike data, Capacitor | **Blocked / not in scope** | Requires A-11 revisit (SRS §11.2, line 824); Phase 3 gate |
| **12** | Launch readiness | **Blocked on #90** | SRS §11.5 sign-off (issue #90) + G-03 legal review (§11.1) |

**Phase boundary check (AGENTS.md #6, `ISSUE_SKILL_MAP.md` rule 6):** Phase 1 exit = "every open Phase-1 issue is closed and green." `gh issue list` shows zero open issues tagged Step 1–7; #43 (the last Phase-1 QA gate) closed 2026-11-17. **The boundary is crossed; Phase 2 execution is legitimately underway** (PR #95 on step 8, issues #85–#89 filed).

---

## 3. Critical path and blocked items

**Critical path (step 8 → step 9 → launch):**

1. **PR #95 (step 8, #85)** — the single gating item. Ledger module + commission rules + T-05 are written; the PR is mergeable into `staging` but has sat unmerged since 2026-12-07 re-pointing. Every step-9 issue (#87 statements/payouts, #88 disputes) depends on `payouts.paid_at` and the ledger tables that #95 delivers (#88 body: "Depends on `payouts` (FR-LED-04)").
2. **#86 (step 8 promotions)** — independent of #95's merge; can proceed in parallel. `PROMO_INVALID` placeholder in `modules/pricing` blocks T-05 promo cases in #89 E.8.
3. **#87 → #88 (step 9)** — sequential within step 9 (disputes reference payout rows). #88 also needs the `holidays` config value (§4), which is a §11.5 TBD tracked in #90.
4. **#89 (QA plan E)** — E.1–E.4 startable now against #85's work (once #95 merges to `staging`); E.5–E.7 blocked by #87; E.8 by #86.
5. **Step 10 (reports P2)** — no issue filed; recommend filing before #87 lands so the P2 report surface (FR-REP-01 P2) is scoped.

**Blocked items (today):**

| Item | Blocked on | Unblock path |
|---|---|---|
| #87, #88 (step 9) | PR #95 merge | Review + merge #95 |
| #89 E.1–E.4 | PR #95 merge (needs `modules/ledger` on `staging` for the coverage-gate extension E.4) | Same |
| #90 sign-off items `noshow.refund_policy`, `late.collection_method` | Business decision | Sign-off **before step 9 payouts PR merges** (#90 acceptance criteria — these change money flows) |
| G-01 (Xendit sandbox check, §11.1) | No evidence recorded | Confirm Disbursement API availability before #87 lands; Fallback: FR-LED-04 CSV export |
| `block-non-staging` FAILURE on PR #95 (run 44179485559) | Stale check from the main-targeted era | `main` is protected; the check ran on a pre-branching-era trigger. Stale state only — `enforce-pr-base` on `staging` is green (run 44168621462, 2026-12-07); merge via GitHub UI or re-run |

**Not blocked:** #86 (promotions, parallel work), #91 (CI hardening, housekeeping), #44 (tracker, automation-managed).

---

## 4. Stalled issues and concrete unblocking proposals

### PR #95 — 3 weeks unmerged (the de facto critical-path stall)

- **Fact:** opened 2026-11-17, re-pointed `main`→`staging` 2026-12-07 with a §8 exception log in the body (per `AGENTS.md` §8 reconciliation rule); `mergeable: MERGEABLE`; no review activity; the failing `block-non-staging` check (run 44179485559) is stale main-branch state.
- **Unblock proposal (this week):**
  1. A human reviewer (Backend Specialist persona or repo owner) runs `gh pr review` on #95 with the T-05 table from SRS §10 (P 25000 → commission −4500 @ 1800 bps; roundHalfUp boundary at P 33333) and confirms migration `0009` applied to `kayooh_test` (never the dev DB `kayooh` — #32 invariant, `ISSUE_SKILL_MAP.md` rule 3).
  2. Merge to `staging` from the GitHub UI (the CI check is stale; re-running `block-non-staging` is not required — it only guards `main`).
  3. If review is blocked by missing T-05 test cases, file them as a follow-up step-8 sub-issue rather than holding the merge.

### #86 (step 8 promotions) — unowned, parallel work

- **Fact:** `PROMO_INVALID` placeholder means `modules/pricing` returns 422 for any promo code; #89 E.8 cannot test promo math (opt-in/opt-out snapshot, A-08) until this lands.
- **Unblock proposal:** Assign to Backend Specialist; scope is FR-PRC-01.3 promo-code validation (`max_uses` exhaustion, expiry, unauthenticated `promoCode` → 401) + integer-only discount math (INV-5). No dependency on #95 — can merge in parallel.

### #90 (TBD sign-off) — launch blocker with a strict deadline

- **Fact:** checklist in issue body has 0 of 7 TBD rows signed off; acceptance criteria require `noshow.refund_policy` and `late.collection_method` sign-off **before the step-9 payouts PR (#87) merges** because both change money flows.
- **Unblock proposal:** Route #90 to the product/business owner now (not at launch) with the two money-flow items first (`noshow.refund_policy`: full_refund vs retain_full — A-03; `late.collection_method`: payment_intent vs offline_cash — A-09), then the rest. Defer-with-risk is allowed per the issue body, but a deferral note must be recorded in comments before #87 lands.

### #91 (CI hardening for the audit workflow)

- **Fact:** `opencode-roadmap-audit.yml` currently has `persist-credentials: true` on both checkout steps (lines 34, 117 of `.github/workflows/opencode-roadmap-audit.yml`) and passes `OPENCODE_GITHUB_TOKEN` with repo scope to the agent (lines 46, 129). PR #100 addresses the prompt-side guardrail (report-only directive in `.opencode/agents/tpm.md`) but not the credential/permission hardening in the workflow file itself. PR #100 is open with no checks reported.
- **Unblock proposal:** Merge #100 first (small docs change), then split #91's remaining checkboxes (read-only token scope, HEAD-sha mutation guard, `persist-credentials: false`) into a follow-up PR. The workflow-level guard (HEAD-sha before/after) is the only hard guarantee; the prompt directive alone is advisory.

---

## 5. Unresolved SRS §11.5 TBD decisions blocking launch

Source: `SRS_Jambi_Bike_Rental_Platform.md` §11.5 ("Decisions still owed by the business (implemented as config, section 4)") and §4 seeds (illustrative mock data). Tracked in **#90**; no row is signed off.

| TBD | Fixture in §4/seed | Why it matters |
|---|---|---|
| Rental rates & billing unit (weekday/weekend tiers) | `pricing_rules` seed, `pricing.billing_unit_minutes` = 60 | Real money flows |
| Late fees: rate, grace, escalation, **collection_method** | `late.fee_per_30min_idr` = 20000, `late.grace_minutes` = 15, **FIXTURE `payment_intent`** | `collection_method` changes FR-PAY-03 behavior; **sign-off before #87 merges** |
| Booking window params (slot, min/max duration, advance days, max quantity, max per phone) | `booking.slot_minutes` = 15, min/max = 60/1440, `max_advance_days` = 7, `max_quantity` = 5, `max_active_reservations_per_phone` = 3 (A-19) | Affects guest checkout anti-spam |
| Lost-unit penalty & claim owner share | `penalty.lost_unit_idr` = 4000000, `claims.owner_share_bps` = 10000 | FR-RNT-04 escalation values |
| **`noshow.refund_policy`** | FIXTURE `full_refund` (A-03) | **Highest-risk TBD: determines whether paid 50% DP is forfeited on no-show. Sign-off before #87 merges.** |
| Payment minimum, QR voucher TTL, reallocation response time, photo min/max, report thresholds, holidays list | `payments.min_charge_idr` = 10000, `qr.voucher_ttl_seconds` = 60, `reallocation.response_minutes` = 30, `condition.min/max_photos` = 1/8, `reports.repeat_fault_threshold/window_days` = 3/90, `holidays` = [] | `holidays` needed by #88 (business-day computation for dispute `due_at`) |

**Gate status:** G-01 (Xendit sandbox — Disbursement API) has no recorded check; required before #87 payouts work. G-03 (legal review of phone-number PII handling, §11.1) has no recorded check; required before production launch. **Recommend:** record G-01/G-03 evidence in #90 comments (or a new gate issue) so the launch gate is auditable.

---

## 6. ISSUE_SKILL_MAP.md staleness check

`ISSUE_SKILL_MAP.md` (27 lines, pointer doc) is **accurate as written** — it deliberately defers issue state to `gh issue list` + this report, so per-issue movement does not require edits. Three reality-deltas worth noting (none require a map edit):

1. **Phase boundary crossed.** `ISSUE_SKILL_MAP.md` rule 6 says Phase 2 starts "only when every open Phase-1 issue is closed and green." The open-issue list shows zero open Step 1–7 issues; #43 (last Phase-1 QA gate) closed 2026-11-17. The map's exit-list mechanism ("whatever `gh issue list` shows open") is working as designed — no stale hard-coded issue list to correct.
2. **`block-non-staging` stale FAILURE** on PR #95 (run 44179485559, 2026-12-14) vs. `enforce-pr-base` green on `staging` (run 44168621462, 2026-12-07). The map's "all PRs target `staging`; `main` is promotion-only" rule is intact; the failing check is pre-branching-era state. No map change, but worth a note to the repo owner: the stale check on `main` will not block anything (main is protected + promotion-only).
3. **New sign-off tracker #90** exists for §11.5; the map's "implementation order & phase boundary" pointer to SRS §12+§11.5 remains correct (no new source doc was introduced).

**No corrections to `ISSUE_SKILL_MAP.md` are needed this run.**

---

## 7. Recommendations (for the next audit cycle or a human session)

- [ ] **Merge PR #95** (T-05 review + merge; unblocks #87, #88, #89 E.1–E.4). Highest-leverage action.
- [ ] **Assign #86** (promotions) to Backend Specialist — parallel to #95 merge.
- [ ] **Route #90 money-flow TBDs to business owner now**; sign-off `noshow.refund_policy` + `late.collection_method` before #87 lands.
- [ ] **Merge PR #100** (TPM report-only directive), then continue #91 with the remaining workflow hardening checkboxes (`persist-credentials: false`, read-only token, HEAD-sha guard).
- [ ] **File a step-10 issue** (reports FR-REP-01 P2) so it is on the tracker before step 9 closes.
- [ ] **Record G-01 (Xendit Disbursement) and G-03 (legal review) evidence** — currently no trace of either check; both are §11.1 launch gates.

*Report written to `.github/roadmap-audit-report.md` by the TPM audit agent (read-only, per #91/PR #100 guardrail: no commits, no branches, no issue mutations this run).*
