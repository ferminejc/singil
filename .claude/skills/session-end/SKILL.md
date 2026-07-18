---
name: session-end
description: Close out a Singil build session. Runs the quality gate (format, analyze, test, codegen freshness), updates PROGRESS.md, syncs SPEC.md if scope changed, and drafts a conventional commit message. Use before ending any working session.
---

# Session End

Run the full gate. A session may not end with a failing gate — fix or explicitly hand over the failure in the session log.

1. **Quality gate**, in order:
   - `dart format .`
   - `dart run build_runner build --delete-conflicting-outputs` if any freezed/riverpod-annotated file changed this session
   - `flutter analyze` — must report zero issues
   - `flutter test` — must be fully green
2. **Update PROGRESS.md**:
   - Check off completed acceptance criteria under the ACTIVE phase
   - If the phase is fully complete, move the **ACTIVE** marker to the next phase
   - Add one session-log line (newest first): date · phase · what shipped · what's next
3. **SPEC.md sync**: if scope changed this session, update the relevant SPEC.md section now and say exactly what changed. Code and spec must not disagree at commit time.
4. **Commit**: stage related changes and draft a conventional commit message, e.g. `feat(billing): generate monthly bills with utang carry-over` or `test(domain): cover shared-meter split remainder`. Run `git add` and `git commit`. **Never `git push`** — the owner pushes manually.
5. **Handover summary** (3–6 lines): what shipped, what's next, any open questions — written so the next session can start cold from PROGRESS.md alone.
