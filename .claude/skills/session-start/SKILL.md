---
name: session-start
description: Start a Singil build session. Loads SPEC.md and PROGRESS.md, confirms the ACTIVE phase, checks repo health, and produces a short plan for approval before any code is written. Use at the beginning of every working session.
---

# Session Start

Run these steps in order. Do not write or edit application code during this skill.

1. Read `PROGRESS.md`. Identify the phase marked **ACTIVE** and its unchecked items.
2. Read only the SPEC.md sections that phase needs: the feature specs (§6) and, if the phase touches money, the billing rules (§5) and data model (§4). Do not load the whole spec into working memory if the phase doesn't need it.
3. Check repo health: `git status` (uncommitted work from a previous session?), then `flutter analyze` and `flutter test` to confirm the baseline is clean. If the baseline is broken, fixing it becomes step one of the plan.
4. Output, in this order:
   - **Phase**: which phase is active and which acceptance criteria remain
   - **Plan**: 3–6 concrete steps for this session, smallest shippable slice first
   - **Open questions**: anything in SPEC.md marked as a question, or any ambiguity that blocks the plan (ask now, not mid-build)
5. Wait for explicit approval before writing code.

Rules: never start a phase other than the ACTIVE one; if the session goal the user states conflicts with SPEC.md, flag it as a spec change and get SPEC.md updated first. If this session follows unrelated prior context, recommend `/clear` before proceeding.
