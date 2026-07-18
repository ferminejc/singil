# PROGRESS.md — Singil Build State

> Claude Code: build only the phase marked **ACTIVE**. Update this file at the end of every session via `/session-end`.

## Phase status

### v1.0 — MVP
- [ ] **P1 — Foundation** ← **ACTIVE**
  - [ ] Flutter project scaffold (Riverpod, go_router, freezed, very_good_analysis wired)
  - [ ] Supabase project linked; initial migration: profiles, properties, units, tenants, tenancies, meters, utility_rates, meter_readings, bills, bill_line_items, payments, sms_messages
  - [ ] RLS policies on all v1 tables + policy tests
  - [ ] Auth flow (register, login, reset, profile setup)
  - [ ] Property / unit / tenant CRUD + move-in wizard (F1–F3 acceptance criteria)
- [ ] P2 — Billing engine: readings entry, §5 rules as pure functions + unit tests, bill generation, payments & utang (F4–F6)
- [ ] P3 — Statement image + Semaphore Edge Function + SMS log (F7–F8)
- [ ] P4 — Dashboard + Android/iOS/Web polish pass (F9)

### v1.1 — Operations
- [ ] P5 — Receipts + recurring charges/penalties (F10, F12)
- [ ] P6 — Scheduled SMS via pg_cron (F11)
- [ ] P7 — Expenses + reports/CSV (F13–F14)

### v2.0 — Tenant-facing
- [ ] P8 — Portal tokens + portal web view (F15)
- [ ] P9 — GCash proof upload + review queue (F16)
- [ ] P10 — Maintenance + announcements (F17–F18)
- [ ] P11 — Lease PDF (F19)

### v2.1 — Scale & team
- [ ] P12 — Roles / RLS rework + invites (F20)
- [ ] P13 — Documents & photos + vacancy view (F21–F22)

### v3.0 — SaaS
- [ ] P14 — Plans + PayMongo subscriptions (F23)
- [ ] P15 — Payment links + webhook (F24)
- [ ] P16 — Push notifications (F25)
- [ ] P17 — Offline reading queue (F26)
- [ ] P18 — Full data export (F27)

## Open questions
- Equal-split shared meter needed in v1.0, or defer to v1.1? (SPEC supports it; confirm before P2.)
- Penalty policy defaults — confirm grace days per property type before P5.

## Session log
<!-- newest first: date · phase · what shipped · what's next -->
- 2026-07-18 · Kit created · SPEC/CLAUDE/PROGRESS + .claude scaffolding in place · Next: P1 scaffold
