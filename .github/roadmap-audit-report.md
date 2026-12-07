# Roadmap Audit Report — Jambi Bike Rental Platform

**Run:** weekly `opencode-roadmap-audit` · 2026-12-07 · **Persona:** Technical Project Manager (AGENTS.md #6)
**Sources:** `gh issue list --state all` (8 open, 36 closed), `gh pr list` (3 open; 91 closed/merged incl. #94 promotion 2026-11-17), `SRS_Jambi_Bike_Rental_Platform.md` v1.3 §12 (line 807) & §11.5 (line 801), `ISSUE_SKILL_MAP.md` (27-line pointer), `docs/phase1_step5_step7_plan.md`, `.github/workflows/opencode-roadmap-audit.yml`, previous report (2026-11-16, committed in HEAD `cdc2adf`).

---

## 1. Open issues and PRs (raw state)

**Open issues (8):**

| # | Title (abridged) | Persona labels | SRS §12 step |
|---|---|---|---|
| #85 | [Step 8] Ledger posting + commission rules engine (T-05) | Backend Specialist, enhancement | Phase 2, step 8 |
| #86 | [Step 8] Promotions engine — replace `PROMO_INVALID` placeholder (T-05) | Backend Specialist, enhancement | Phase 2, step 8 |
| #87 | [Step 9] Weekly statements + Tuesday payouts (T-06) | Backend Specialist, enhancement | Phase 2, step 9 |
| #88 | [Step 9] Dispute workflow | Backend Specialist, enhancement | Phase 2, step 9 |
| #89 | [Step 8/9] QA Phase 2 plan E — T-05/T-06, ledger invariant, coverage gate extension | Quality Assurance & SDET | Phase 2 QA gate |
| #90 | [TBD] Business sign-off of SRS §4 config decisions before launch | Technical Project Manager | Launch gate (§11.5) |
| #91 | [Housekeeping] Harden `opencode-roadmap-audit.yml` — read-only agent | Technical Project Manager, enhancement | n/a (CI) |
| #44 | 📋 Roadmap Audit Tracker — weekly TPM status reports | Technical Project Manager | n/a (tracker) |

**Open PRs (3) — all mis-targeted to `main` (violation of `ISSUE_SKILL_MAP.md` execution rule 3 / AGENTS.md §8), all blocked by the `block-non-staging` check:**

| PR | Title | Base | Target | Files / +− | Check state | Created |
|---|---|---|---|---|---|---|
| #95 | "Done." (closes #85) | `opencode/issue85-20261117210023` | **`main`** | 15 files, +4164/−18 | `block-non-staging` **fail** | 2026-11-17 |
| #96 | "Phase 1 done; Phase 2 via PR #95." | `opencode/schedule-f489eb-20261123103508` | **`main`** | 1 file, +75/−32 | `block-non-staging` **fail** | 2026-11-23 |
| #97 | "Phase 1 done; Phase 2 path #85→#88; fix PRs." | `opencode/schedule-d8eba4-20261130112409` | **`main`** | 1 file, +45/−53 | `block-non-staging` **fail** | 2026-11-30 |

All three are `mergeable: MERGEABLE` but `mergeStateStatus: BLOCKED`. PR #95's body self-admits "mis-targeted to `main` — flagged" (echoed in #96/#97 bodies).

**Closed this cycle:** #43 (QA plan D remainder, 2026-11-17), #64 (admin owners list, via PR #65), #66 (offline round-trip, via PR #75), #67 (T-14 breadth, via PRs #68–#72). Most recent merges: PR #94 (Promote staging→main, 2026-11-17 20:48), PR #93 (Kasera Pay gateway, feature branch — pre-§8 drift, see §5 below). HEAD here is the #93 merge commit (`cdc2adf`).

---

## 2. Progress per Phase 1 step (SRS §12, lines 807–824)

| Step | Scope | Status | Evidence |
|---|---|---|---|
| 1 | `packages/db` schema, RLS, seed; T-02/T-08/T-11/T-12 | **Done** | #15 closed 2026-11-06; #42 seed remainder closed; migrations up to `packages/db/drizzle/0009` |
| 2 | Identity, config, audit, error envelope, idempotency | **Done** | #29 (PR #30), #40/#41 contracts + routes (closed) |
| 3 | Inventory core, FR-PRC-01 w/o promos, FR-PAY-02/03; T-01/T-04/T-09/T-10 | **Done** | #27, #16, #31, #34, #33 closed; Xendit adapter landed via PR #93 (Kasera gateway, gate G-01) |
| 4 | FR-INV-03 jobs + sweeper; T-03 | **Done** | #17, #18 closed; `modules/jobs` |
| 5 | Staff PWA + rental lifecycle; T-07/T-15/T-16 | **Done** | Plan A: #35–#39 closed (PRs #56/#59/#48/#51/#52); pivot #28/#26/#25 closed |
| 6 | Catalog + renter site; T-13 | **Done** | #6–#10, #19, #20–#23, #25–#26 closed; T-13 e2e in #43 plan (PR #43-spec, merged via PR #77 window fix) |
| 7 | Owner dashboard (FR-REP-01 P1) + admin console | **Done** | #11/#12/#13 closed (PR #60 admin console); #64 (admin owners list) closed via PR #65 |
| **Phase 1 QA gate** | Plan D remainder (#43), T-14 breadth (#67), offline round-trip (#66) | **Done** | #43, #66, #67 all **closed** on 2026-11-12/17; coverage gate + T-14 PRs A–D merged (PRs #68–#72), D.8 gate in PR #77 |

**Phase 1 is complete and promoted to `main`** (PR #94, 2026-11-17). No open Phase-1 issues remain — the phase boundary in `ISSUE_SKILL_MAP.md` execution rule 6 is satisfied, and the open Phase-2 issues (#85–#89) are legitimate.

**Phase 2 steps 8–9: in progress, not landed.** No step-8/9 code is on `staging` yet: the work exists only in open PR #95 (ledger module: `apps/api/src/modules/ledger/{index,money,posting,rules}.ts`, `commission_rules`/`ledger_entries` schema in `packages/db/src/schema.ts` + migration `0009_stormy_human_torch.sql`) — blocked, unreviewed, mis-targeted. Steps 8–9 are therefore **0% merged** despite issues #85–#89 being open and PR #95 claiming "Done." for #85.

---

## 3. Current critical path and blocked items

**Critical path (to launch):**
1. **Rebase PR #95 from `main` → `staging`** (or re-target; content unchanged) and merge it: #85 (ledger + commission, T-05) lands.
2. **#86** (promotions engine, replaces `PROMO_INVALID` placeholder in `apps/api/src/modules/pricing/quote.ts`) — same step 8; ledger reads the `discount_idr`/`owner_promo_bps` snapshot #86 creates, so #86 must land with/after #85 (triage comment on #86 confirms the sequencing).
3. **#87** (statements + payouts, T-06) — hard-depends on #85's `ledger_entries`+`week_key` merge; triage comment flags **gate G-01** (Xendit/Kasera sandbox Disbursement API must be confirmed enabled) before merge.
4. **#88** (disputes) — hard-depends on #87's `payouts.paid_at`/`payout_id`.
5. **#89** (QA plan E: T-05/T-06, double-entry invariant, coverage gate extension to `modules/ledger`) — E.1–E.4 unblock once #85/#86 land; E.5–E.7 need #87.
6. Launch gate: **#90** business sign-off (see §5) + SRS §11.1 G-03 legal review (referenced in #90 body).

**Blocked items:**
- PRs #95/#96/#97: blocked by the `block-non-staging` check (they target `main`), violating AGENTS.md §8 (`main` is promotion-only via `.github/workflows/sync-main.yml`) and `ISSUE_SKILL_MAP.md` rule 3. This is the single biggest stall in the repo: step-8 work cannot merge until re-targeting.
- #87: blocked by #85 merge + G-01 disbursement check (triage comment, 2026-11-17).
- #88: blocked by #87 (triage comment).
- #89 E.5–E.7: blocked by #87 (triage comment).
- #91: not blocked; pure CI hardening of `.github/workflows/opencode-roadmap-audit.yml` (current file, lines 33–34: `persist-credentials: true` + checkout token with `issues: write` job permission — exactly the write surface #91 demands removing; the agent prompt in the workflow already states the no-commit contract, but the workflow itself still passes a repo-scoped PAT into the agent process).

No issue carries an explicit `blocked-by` label; dependencies above are sourced from triage comments on #87/#88/#89 and SRS §12 ordering.

---

## 4. Stalled issues and concrete unblocking proposals

**A. PRs #95 / #96 / #97 (the real stall).** Open since 2026-11-17/23/30 — 33 to 20 days. All three target `main` and fail `block-non-staging`, so *no* step-8/9 work can land on `staging`, which blocks #87→#88→#89. Two of the three (#96, #97) are audit-run report PRs (`.github/roadmap-audit-report.md` only), created by scheduled runs that broke the read-only contract #91 describes (same incident pattern as PR #76 cited in #91's body).

*Proposal (one authorized session, or three mechanical PRs):*
1. Re-base PR #95's branch `opencode/issue85-20261117210023` onto `staging` and change its base to `staging` (content: 15 files, ledger module + migration). Log the exception in the PR body per AGENTS.md §8 reconciliation rule (PR landed-history drift: created 2026-11-17, *after* PR #57 (2026-11-12) already enforced non-staging blocking — so it was created in direct violation, not drift; document that in the body).
2. Close #96 and #97 without merging: their only content is the audit report file, which the 2026-12-07 run delivers via the run summary + #44 comment (workflow "Post report to tracking issue", `.github/workflows/opencode-roadmap-audit.yml` lines 85–92) — no repo write needed. Merging them would push `main` with a report-only diff, breaking the fast-forward promotion chain.
3. Execute #91 to prevent recurrence: `persist-credentials: false` on both checkout steps, drop the PAT from the agent env (agent needs read + issue-comment only, `issues: write`), add HEAD-before/after mutation guard, keep the output-only contract in the prompt. #91 branches from `staging`.

**B. #87 / #88 / #89 — sequenced stalls, not independent.** Unblocked mechanically by A.1 (merge #95 on `staging`). #87 additionally needs G-01: have the platform owner confirm the disbursement (payout) API is enabled in the Kasera/Xendit sandbox (gate per SRS §11.1, cited in #87 triage comment). #88 then lands; #89 E.1–E.4 can start as soon as #85/#86 are on `staging` — recommend QA split #89 into two sub-PRs (E.1–E.4 with #85/#86, E.5–E.7 with #87) to mirror the T-14 A–D pattern used in 2026-11-12.

**C. #90 — stalled by design, waiting on business, not engineering.** Open since 2026-11-17 with zero checklist items signed off. It does *not* block Phase 2 development (SRS §4 config-driven design, confirmed in #90 body) but blocks **launch**. Highest-risk items per #90: `noshow.refund_policy` and `late.collection_method` must be signed off *before* the #87 payouts PR merges, since both change money flows. *Proposal:* route #90 to the business stakeholder now with a decision deadline tied to #87 merge (i.e., before step 9 lands), and pre-agree deferral-risk comments for the long tail (`holidays`, seed outlet lat/lng, `reports.*`). G-03 legal review (§11.1) runs in parallel.

---

## 5. Unresolved SRS §11.5 TBD decisions blocking launch

Per `SRS_Jambi_Bike_Rental_Platform.md` §11.5 (line 801) and §4 seeds (mock/FIXTURE data only). Sign-off is being tracked exclusively in **#90**; none of the checklist items there is marked signed-off as of this run. Items:

| TBD (SRS §4 key) | FIXTURE seed | Notes / risk |
|---|---|---|
| Rental rates + billing unit, weekday/weekend tiers (`pricing_rules`, `pricing.billing_unit_minutes`) | 60 | Seed pricing is mock, not policy (§4 note) |
| Late fees (`late.fee_per_30min_idr`, `late.grace_minutes`, `late.escalation_minutes`, **`late.collection_method`**) | 20000 / 15 / — / `payment_intent` | **Blocks step 9 (#87) merge per #90 AC** — `collection_method` changes FR-PAY-03 behavior |
| Booking window params (`booking.slot_minutes`, min/max duration, `max_advance_days`, `min_lead_minutes`, `max_quantity`, `max_active_reservations_per_phone`) | 15 / 60–1440 / 7 / 0 / 5 / 3 | A-19 on per-phone cap |
| Lost-unit penalty + claim share (`penalty.lost_unit_idr`, `claims.owner_share_bps`) | 4,000,000 / 10000 | No digital deposit exists (SRS §11.4); business must confirm the offline-collateral policy (A-12) instead |
| **`noshow.refund_policy`** | `full_refund` | **Highest-risk TBD in #90**: decides whether paid 50% DP is forfeited on no-show; must precede #87 merge |
| Long tail (`payments.min_charge_idr`, `qr.voucher_ttl_seconds`, `reallocation.response_minutes`, `condition.min/max_photos`, `reports.*`, `holidays`, seed outlet geo/hours) | 10000 / 60 / 30 / 1–8 / 3/90 / — | FIXTURE placeholders; real data before launch |

FIXED-by-PRD values already implemented (no decision owed, sanity-check only): `hold.checkout_minutes` 15, `noshow.grace_minutes` 60, `commission.default_rate_bps` 1800 `pre_discount`, `promo/late.owner_share_bps` 5000, `payout.min_idr` 100000, `dispute.raise_window_days` 7, `dispute.resolve_business_days` 3, `booking.dp_rate_bps` 5000 (per #90 body table).

Also launch-relevant outside §11.5: SRS §11.1 **G-03** (legal review of renter personal data) and **G-01** (disbursement API, gates #87) are open per #90/#87 triage; Phase 3's `feature.sister_outlets_enabled` (SRS §12 step 11, A-11) remains disabled pending revisit.

---

## 6. ISSUE_SKILL_MAP.md staleness check

`ISSUE_SKILL_MAP.md` is the 27-line pointer (post-PR #70, merged 2026-11-12): it defers per-issue state to `gh issue list` + this report and keeps only execution rules 1–6. **The pointer structure is still accurate.** What has moved since the last audit (2026-11-16 report, committed at `cdc2adf`):

1. **#43 closed (2026-11-17)** — the previous report listed #43 as the *sole* open Phase-1 item and critical path. It is now closed (QA plan D remainder: T-07/T-13/T-15/T-16 specs, PRs #68–#72/#75/#77/#43-close). The map's rule 6 ("Phase 2 starts when every open Phase-1 issue is closed") is now *satisfied* — the map needed no edit; the open-issue list moved.
2. **Phase 2 issues #85–#91 opened (2026-11-17)** — all labeled per the persona→agent routing table in the map; routing matches reality (#85–#88 → Backend Specialist, #89 → QA, #90/#91 → TPM). No stale routing.
3. **New violation class the map does not anticipate:** three *report-only* PRs (#96, #97, and by extension the current run's delivery path) now target `main` because the audit workflow writes a file into the repo and a later step PRs it — while #91 (open) is asking to make the agent read-only. Until #91 lands, the map's rule 3 ("all issue-fix PRs target `staging`") and the audit's "write the report file" instruction are in tension: the file write is fine; the *delivery* must go through run summary + #44 comment only. Recommend #91's fix include explicitly closing report PRs to `main` (proposal §4.A.2 above).
4. No changes needed to `SRS §12`/`§11.5` references or the plan-doc pointer (`docs/phase1_step5_step7_plan.md` A–G is now fully landed; the open work is tracked by issues #85–#89, not the plan doc).

**Net: no corrections to `ISSUE_SKILL_MAP.md` required this run.**

---

## 7. Recommendations (for a human / authorized session — this run does not act)

1. Re-target PR #95 to `staging` and merge; close #96/#97 with a note that delivery moved to run-summary/#44 (log exception per AGENTS.md §8).
2. Execute #91 (read-only audit agent) from a `staging` branch; include the #96/#97 close in the same or follow-up PR.
3. Sign-off drive on #90, prioritized: `noshow.refund_policy` + `late.collection_method` **before** #87 merge; remainder before launch.
4. Confirm G-01 disbursement sandbox for #87.
5. Split #89 into E.1–E.4 (with #85/#86) and E.5–E.7 (with #87) sub-PRs, mirroring T-14's A–D pattern.
