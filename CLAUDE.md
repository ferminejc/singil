# CLAUDE.md — Singil

Boarding house & apartment management app for Filipino landlords. Flutter (Android · iOS · Web) + Supabase.

**Read order at session start: `SPEC.md` → `PROGRESS.md`.** SPEC.md is the source of truth for what to build; PROGRESS.md says which phase is ACTIVE. Build only the ACTIVE phase. Use `/session-start` to begin and `/session-end` to close every session.

## Stack (pinned — never substitute)
- Flutter latest stable, Dart 3
- State: Riverpod + `riverpod_generator` (no GetX, no raw Provider, no setState architecture)
- Navigation: go_router, typed routes, path URLs on web (no `#`)
- Backend: Supabase (Postgres + Auth + RLS + Edge Functions + Storage)
- Models: freezed + json_serializable
- Lints: `very_good_analysis` — zero warnings policy
- SMS: Semaphore, called **only** from a Supabase Edge Function

## Commands
```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # after model/provider changes
dart format .
flutter analyze          # must be clean before session end
flutter test             # must be green before session end
flutter run -d chrome    # web check; also verify Android before phase completion
supabase db diff / supabase migration new <name>           # schema changes = migration files only
```

## Architecture (feature-first)
```
lib/
  app/          # root widget, router, theme
  core/         # shared utils, extensions, constants, common widgets
  features/<feature>/
    data/           # repositories, DTOs, Supabase queries
    domain/         # entities + business rules — PURE DART
    presentation/   # screens, widgets, Riverpod controllers
```
- Dependencies point inward: presentation → domain ← data. `domain/` imports **no** Flutter and **no** Supabase.
- Presentation never calls Supabase directly — always through a repository.
- All billing/utang math lives in `features/billing/domain/` as pure functions with unit tests (rules in SPEC.md §5).

## Hard rules
- **Money is integer centavos (`int`), everywhere.** Never `double`, never floats in SQL. Column suffix `_centavos`.
- Dates: `timestamptz` in DB; display in Asia/Manila via `intl` (`₱#,##0.00`, `MMM d, yyyy`).
- Every table gets RLS scoped to the landlord before it gets data. `service_role` key exists only in Edge Function env — never in the app, never in the repo.
- Secrets via `--dart-define`; nothing sensitive committed. `.env*` files are off-limits.
- Consumption is derived from readings, never stored. Negative consumption is a validation error unless the reading is flagged `meter replaced`.
- Issued bills are immutable — corrections are `adjustment` line items, never edits or regeneration.

## Naming (Dart style)
Files/folders `snake_case` · classes `UpperCamelCase` · members/constants `lowerCamelCase` (no SCREAMING_CAPS) · privates `_underscore` · screens end in `Screen` · providers follow riverpod_generator naming · Postgres `snake_case` plural tables.

## Testing policy
- Every SPEC §5 billing rule has a unit test before its phase is marked done.
- Repository tests mock the Supabase client; widget tests cover the billing and payment flows.
- Edge cases that must always stay covered: partial payment, utang carry-over, proration, shared-meter split remainder, meter replacement, move-out settlement.

## Subagents
- `code-reviewer` — run after completing a feature or before committing.
- `billing-verifier` — run after touching anything under `features/billing/`, payments, or readings.

## Session end (enforced by /session-end)
`dart format .` → `flutter analyze` clean → `flutter test` green → PROGRESS.md updated (criteria checked, session log line added) → conventional commit message drafted (`feat(billing): …`). Never `git push` — the landlord of this repo pushes manually.
