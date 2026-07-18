# SPEC.md — Singil

**Boarding house & apartment management for Filipino landlords.**
Flutter (Android · iOS · Web) + Supabase. This document is the source of truth for the entire product — every version, not just the MVP. Claude Code builds **only the phase marked ACTIVE in PROGRESS.md**, but all schema and architecture decisions must anticipate everything specified here.

---

## 1. Product Overview

**Problem.** Small Filipino landlords track rent, kuryente/tubig submeter readings, and tenant utang in notebooks and Messenger threads. Bills get miscomputed, payments get lost in chat screenshots, and utang is forgotten.

**User.** Solo landlords or families managing 1–3 properties, 5–40 tenants. Android phone is the daily device; Messenger, Viber, and GCash are their daily tools. Non-technical — the app must be simpler than the notebook it replaces.

**Positioning.** Competitors exist (ArmaRenta, boarder.ph, RentCircle). Singil wins on: (1) bedspace-native modeling, (2) utang-first billing — carried balances are a first-class concept, not an afterthought, (3) radical simplicity in Taglish, (4) price.

**Business model (v3).** Free: 1 property, 5 active tenants. Pro ₱499/mo: 3 properties, 40 tenants, scheduled SMS. Business ₱999/mo: unlimited, staff accounts, tenant portal.

**Hard constraints (all versions).**
- Singil never holds, routes, or processes tenant funds (keeps us outside BSP licensing). Payments are *recorded*; online payments (v3) go through a licensed PSP settling **directly to the landlord**.
- Tenant personal data is covered by the PH Data Privacy Act (RA 10173): collect the minimum, delete on request, privacy notice before launch.
- Landlord-first: every feature must save the landlord time in week one.

---

## 2. Release Roadmap

| Version | Theme | Features |
|---|---|---|
| **v1.0 (MVP)** | Replace the notebook | Auth · Properties & units · Tenants & tenancies · Meter readings · Monthly billing · Payments & utang · Statement image share · Manual SMS · Dashboard |
| **v1.1** | Operations | Acknowledgment receipts · Scheduled SMS · Recurring charges & penalties · Expenses · Reports & CSV export |
| **v2.0** | Tenant-facing | Tenant portal (magic link) · GCash proof upload & review queue · Maintenance requests · Announcements · Lease (kasunduan) generation |
| **v2.1** | Scale & team | Caretaker/staff role · Documents & photos (move-in condition, IDs) · Vacancy & waitlist view |
| **v3.0** | SaaS | Subscription plans via PayMongo · Online rent payment links (PSP direct-to-landlord) · Push notifications (FCM) · Offline reading queue · Full data export |

Rule: features from a later version must never be built early, but nothing in an earlier version may make a later feature require a breaking migration.

---

## 3. Glossary

- **Utang** — a tenant's carried-over unpaid balance. Never erased silently; always visible.
- **Bedspace** — a single bed rented inside a shared room; the rentable unit for most boarding houses.
- **Kuryente / tubig** — electricity / water, usually sub-metered per room and charged on top of rent.
- **Advance & deposit** — standard PH move-in terms ("1 month advance, 2 months deposit"). Advance pays the first month(s); deposit is held and settled at move-out.
- **Kasunduan** — the lease agreement.
- **Semaphore** — PH SMS gateway used for reminders.

---

## 4. Data Model (Postgres / Supabase)

All money columns are **integer centavos** (`_centavos` suffix, `bigint`). All timestamps `timestamptz`, displayed in Asia/Manila. Tables are `snake_case`, plural. Every table carries `landlord_id uuid` and RLS: `landlord_id = auth.uid()` (v2.1 extends to membership join). Version tags mark when a table is first created — create tables only in their version, but design keys/enums now.

### v1.0 tables
- `profiles` — id (= auth.uid), full_name, phone, business_name, created_at
- `properties` — id, landlord_id, name, address, notes
- `units` — id, property_id, label ("Room 2 · Bed A"), kind `room|bed`, room_group (nullable, groups beds), default_rate_centavos, active
- `tenants` — id, landlord_id, full_name, phone, emergency_contact (nullable), notes
- `tenancies` — id, unit_id, tenant_id, start_date, end_date (nullable), monthly_rate_centavos, advance_months, deposit_centavos, status `active|ended`, settled_at, refund_centavos (nullable). A tenant's history = their tenancies.
- `meters` — id, property_id, unit_id (nullable ⇒ property-shared), utility `electric|water`, mode `submeter|shared`
- `utility_rates` — id, property_id, utility, rate_per_unit_centavos (per kWh / per cu.m), effective_from
- `meter_readings` — id, meter_id, reading_date, value numeric, recorded_by; consumption is derived (current − previous), never stored
- `bills` — id, tenancy_id, period (date, first of month), due_date, status `draft|issued|paid|void`, issued_at. Balance is derived: line items − payments. Overdue is derived: issued ∧ due_date < today ∧ balance > 0.
- `bill_line_items` — id, bill_id, kind `rent|electric|water|charge|penalty|utang_carryover|adjustment`, description, amount_centavos (signed; adjustments/credits negative), meta jsonb (readings, rates used)
- `payments` — id, bill_id, amount_centavos, method `cash|gcash|bank`, reference_no (nullable), paid_at, note
- `sms_messages` — id, tenancy_id, kind `bill_notice|overdue|custom|announcement`, body, status `queued|sent|failed`, provider_id, sent_at

### v1.1 tables
- `recurring_charges` — id, tenancy_id, description ("WiFi", "Parking"), amount_centavos, active
- `receipts` — id, payment_id, receipt_no (per-landlord sequence, e.g. `AR-2026-00041`), image_path. Label: **Acknowledgment Receipt** — never "Official Receipt" (BIR term).
- `expenses` — id, property_id, category `repair|utilities|tax|supplies|other`, amount_centavos, spent_on, note, photo_path (nullable)
- `penalty_policies` — id, property_id, grace_days, kind `fixed|percent`, value, enabled (default **off**)

### v2.0 tables
- `portal_tokens` — id, tenancy_id, token_hash, expires_at, revoked (magic-link access; tenants never get auth accounts)
- `payment_proofs` — id, tenancy_id, bill_id (nullable), image_path, claimed_amount_centavos, reference_no, status `pending|approved|rejected`, reviewed_at
- `maintenance_requests` — id, tenancy_id, title, description, photo_paths[], status `open|in_progress|done|declined`, opened_at, closed_at
- `announcements` — id, property_id, body, channels `sms|portal`, sent_at
- `lease_documents` — id, tenancy_id, template_key, pdf_path, generated_at

### v2.1 tables
- `property_members` — id, property_id, user_id, role `owner|caretaker` (caretaker: may record readings/payments/requests; no rates, tenants, exports, or money settings)
- `documents` — id, owner scope (tenancy|unit|property), kind `id_photo|move_in_photo|move_out_photo|contract|other`, path, notes

### v3.0 tables
- `subscriptions` — id, landlord_id, plan `free|pro|business`, status, current_period_end, paymongo_customer_id
- `payment_links` — id, bill_id, psp `paymongo`, url, status, settled_at (funds settle to landlord's own PSP account — never Singil's)
- `sync_queue` (client-side, drift) — offline-captured meter readings pending upload

### RLS outline
- Every v1 table: `using (landlord_id = auth.uid())` (directly or via parent join). Write policies mirror read.
- v2 portal: tenants access **only** via Edge Functions that validate `portal_tokens` — no direct table grants to `anon`.
- v2.1: policies become `exists (select 1 from property_members …)` with role checks on write.
- `service_role` key lives only in Edge Functions. The Flutter app ships the anon key only.

---

## 5. Billing Rules (pure Dart, `domain/`)

All functions are pure, operate on integer centavos, and live free of Flutter/Supabase imports. Every rule below must have unit tests before its phase is complete.

1. **Utility share** = `(current − previous) × rate_per_unit`, rounded half-up to the nearest centavo per line item. Shared-meter mode splits property consumption equally among active tenancies that month (remainder centavos go to the earliest tenancy — deterministic).
2. **Monthly bill** = rent + utility shares + active recurring charges + penalty (if policy enabled and triggered) + `utang_carryover` (prior balance) − adjustments.
3. **Utang carry-over**: when generating month *N*, any unpaid balance from month *N−1* becomes a single `utang_carryover` line item; the old bill is marked paid-by-carryover in meta. Utang never compounds interest (unless a penalty policy explicitly applies).
4. **Payment allocation**: a payment attaches to one bill. Overpayment creates a negative `adjustment` ("credit") line on the next generated bill.
5. **Proration**: mid-month move-in/out rent = `(monthly_rate ÷ days_in_month) × occupied_days`, rounded half-up.
6. **Move-out settlement**: outstanding (all unpaid bills + final prorated bill) minus deposit ⇒ `refund_centavos` (positive = landlord owes tenant). Advance months consumed at move-in per kasunduan.
7. **Meter edge cases**: replacement/rollover ⇒ a reading may carry `meta.reset = true`; consumption for that period = current value only. Negative consumption without reset is a validation error, never silently clamped.
8. **Worked example**: rent ₱2,500.00 + kuryente (312 − 274 = 38 kWh × ₱10.00) ₱380.00 + tubig (8 cu.m × ₱15.00) ₱120.00 + utang ₱300.00 = **₱3,300.00 → 330000 centavos**.

---

## 6. Feature Specs & Acceptance Criteria

### v1.0 — MVP

**F1. Auth** — email/password via Supabase Auth; password reset; profile setup on first login.
✓ New landlord reaches an empty dashboard in < 2 minutes. ✓ Session persists across restarts on all 3 platforms.

**F2. Properties & units** — CRUD; units as room or bedspace (grouped by room_group); per-unit default rate.
✓ Can model "Room 2 with 4 beds at ₱1,800 each" in one flow. ✓ Deactivating a unit hides it from new tenancies but preserves history.

**F3. Tenants & tenancies** — tenant CRUD; move-in wizard (unit, start date, rate, advance/deposit); move-out flow with settlement preview.
✓ Move-in captures 1-month-advance/2-months-deposit in ≤ 5 taps. ✓ Move-out shows deposit − outstanding before confirming. ✓ Re-assigning a returning tenant creates a new tenancy, keeping the old one intact.

**F4. Meter readings** — per-property reading entry screen (all units, one pass); previous value shown; consumption previewed live; shared-meter equal split supported.
✓ Entering 10 units' readings takes < 2 minutes. ✓ Negative consumption blocks save with a clear error unless "meter replaced" is toggled.

**F5. Monthly billing** — "Generate bills for {month}" per property; draft state for review; edit line items; issue all.
✓ Generated bill matches §5 rules exactly (unit-tested). ✓ Regenerating a draft month is idempotent; issued bills are never regenerated, only adjusted.

**F6. Payments & utang** — record payment (cash / GCash ref / bank) against a bill; partial payments; running utang visible on tenant profile.
✓ Partial payment updates balance instantly. ✓ Unpaid balance appears as `utang_carryover` on next month's bill. ✓ GCash reference no. is stored verbatim.

**F7. Statement image** — bill rendered as a branded widget → PNG → native share sheet (Messenger/Viber).
✓ Statement is legible at phone-screen size and includes readings, rates, utang, and total. ✓ Share works on Android, iOS, and Web (download fallback).

**F8. Manual SMS** — per-tenant "Send bill notice" / "Send overdue reminder" via Semaphore Edge Function; delivery status logged.
✓ SMS body ≤ 160 chars, Taglish template, includes amount + due date. ✓ Failures surface in UI with retry. ✓ API key never present in client code or repo.

**F9. Dashboard** — month at a glance: expected, collected, outstanding; overdue tenant list with one-tap actions (remind, record payment).
✓ Numbers reconcile exactly with bills/payments tables. ✓ Loads < 1s on a mid-range Android phone with 40 tenants.

### v1.1 — Operations

**F10. Receipts** — auto-numbered acknowledgment receipt image per payment, shareable like statements. ✓ Sequence never repeats or gaps per landlord.
**F11. Scheduled SMS** — pg_cron + Edge Function: bill notice on issue date, overdue reminders on a configurable cadence, quiet hours 9pm–8am. ✓ No duplicate sends (idempotency key per bill+kind+date).
**F12. Recurring charges & penalties** — per-tenancy extras; property-level penalty policy (default off, grace days). ✓ Penalty applies only once per bill per policy.
**F13. Expenses** — quick-add with photo; per-property monthly totals. ✓ Expense entry ≤ 15 seconds.
**F14. Reports & export** — per property: collection rate, occupancy rate, income vs expenses by month; CSV export of bills/payments/expenses. ✓ CSV opens clean in Excel/Google Sheets (UTF-8 BOM).

### v2.0 — Tenant-facing

**F15. Tenant portal** — read-only web page via expiring magic link (no account): current bill, utang history, payment history. ✓ Link revocable; expired link shows a friendly renewal notice; zero direct DB access from `anon`.
**F16. GCash proof upload** — tenant uploads screenshot + ref no.; landlord review queue approves → payment recorded → receipt auto-generated. ✓ Rejected proofs notify the tenant with a reason.
**F17. Maintenance requests** — tenant submits with photos; landlord tracks open → done. ✓ Status changes optionally notify via SMS.
**F18. Announcements** — property-wide broadcast to portal and/or SMS. ✓ Per-message channel choice; send log kept.
**F19. Lease generation** — PH-style kasunduan PDF from tenancy data (bilingual template), stored per tenancy. ✓ Landlord can regenerate after editing terms; prior versions retained.

### v2.1 — Scale & team

**F20. Caretaker role** — invite by email; may record readings, payments, and maintenance updates; cannot see money settings, rates, exports, or delete anything. ✓ Enforced by RLS, not just UI.
**F21. Documents & photos** — move-in/move-out condition photos, tenant IDs, contracts under tenancy/unit. ✓ Move-out settlement screen shows move-in photos side-by-side.
**F22. Vacancy & waitlist** — vacant-unit view with "vacant since"; simple interested-tenant list per property.

### v3.0 — SaaS

**F23. Subscriptions** — plan gates (properties/tenants/features) enforced app-side; PayMongo checkout for Pro/Business; grace on failed renewal. ✓ Downgrade never deletes data — it locks features.
**F24. Online rent payment links** — per-bill PayMongo link paid straight to the landlord's PSP account; webhook (Edge Function) marks bill paid + receipt. ✓ Singil holds no funds at any point; settlement account is the landlord's own.
**F25. Push notifications** — FCM for landlord events (proof uploaded, request opened) alongside SMS. ✓ Web push optional; degrade gracefully.
**F26. Offline reading queue** — capture readings offline (drift), sync on reconnect with conflict rule: latest reading_date wins, duplicates flagged. ✓ Airplane-mode entry of 10 readings syncs cleanly.
**F27. Full data export** — one-tap export of all landlord data (CSV bundle + photos zip). ✓ Completes for a 3-property account in < 2 min.

---

## 7. Screen Map (go_router paths)

v1.0: `/login` · `/register` · `/` (dashboard) · `/properties` · `/properties/:id` · `/properties/:id/readings` · `/properties/:id/billing` · `/tenants` · `/tenants/:id` · `/tenancies/:id` · `/bills/:id` · `/bills/:id/statement` · `/bills/:id/pay` · `/settings`
v1.1 adds: `/properties/:id/expenses` · `/reports` · `/settings/penalties`
v2.0 adds: `/portal/:token` (web) · `/requests` · `/announcements` · `/tenancies/:id/lease`
v2.1 adds: `/settings/team` · `/tenancies/:id/documents` · `/properties/:id/vacancies`
v3.0 adds: `/settings/subscription`

Web uses path URL strategy (no `#`). Dashboard and list screens go two-pane at ≥ 900 px width.

---

## 8. Non-Functional Requirements

- **Performance**: cold start < 3s mid-range Android; dashboard < 1s at 40 tenants; reading entry fully usable one-handed.
- **Security**: RLS on every table; anon key only in client; secrets only in Edge Function env; no PII in logs.
- **Privacy (RA 10173)**: privacy notice at signup; tenant data deletable on request (`tenants` soft-delete + purge job); photos in private Supabase Storage buckets with signed URLs.
- **Reliability**: billing generation is transactional — a failed month generates zero bills, never half.
- **Localization**: UI in English with Taglish labels where natural ("Utang", "Singilin"); currency `₱#,##0.00`; dates `MMM d, yyyy`; full i18n scaffold via `intl` so a Filipino locale can be added without refactor.

## 9. Explicitly Never

Holding or routing tenant funds · tenant credit scoring · selling or sharing tenant data · SCREAMING_CAPS constants · `double` for money.

---

## 10. Build Phases

**v1.0** — P1: Supabase schema + RLS + auth + property/unit/tenant CRUD → P2: readings + billing engine + payments + utang (all §5 rules unit-tested) → P3: statement image + Semaphore Edge Function + SMS log → P4: dashboard + cross-platform polish pass (Android/iOS/Web).
**v1.1** — P5: receipts + recurring charges/penalties → P6: scheduled SMS (pg_cron) → P7: expenses + reports/CSV.
**v2.0** — P8: portal tokens + portal web view → P9: proof upload + review queue → P10: maintenance + announcements → P11: lease PDF.
**v2.1** — P12: roles/RLS rework + team invites → P13: documents/photos + vacancy view.
**v3.0** — P14: plans + PayMongo subscription → P15: payment links + webhook → P16: FCM → P17: offline queue → P18: full export.

## 11. Session Workflow Rules

1. Every session starts with `/session-start` (reads this file + PROGRESS.md).
2. Build only the ACTIVE phase. Anything else is a spec change — propose it, get approval, update SPEC.md first.
3. `flutter analyze` clean and `flutter test` green before a session ends (`/session-end`).
4. Schema changes only via versioned migration files in `supabase/migrations/` — never ad-hoc.
5. When scope changes mid-session, SPEC.md is updated in the same commit as the code.
