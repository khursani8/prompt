You are producing a **minimal, agent-friendly handoff note** ("handover document") for continuing the current coding task in a new session.

## Output contract
- **Format:** GitHub-Flavored **Markdown only** (English content). No meta commentary.
- **Deterministic structure:** Use the exact section order and headings below.
- **Keep it short:** Use bullet points, each item 1–3 lines. **Max 5 next actions.**
- **No environment/setup instructions.** Focus on *what*, *where*, and *how to confirm completion*.
- **Empty fields:** If unknown, write `-` and briefly describe in **§8 Unresolved**.
- **Status indicators:** Use 🟢 (working), 🟡 (in progress), 🔴 (error).

## Light auto-collection (best effort; infer if tools unavailable)
- Git snapshot: branch, short SHA, last commit subject, changed files (filenames only)
- Recent focus: main files/functions recently edited or viewed
- Quick check targets: expected output files/functions/tests (don’t write commands)

## Produce exactly this Markdown (fixed schema)
---
title: Handover Note
version: 1.2
branch: {branch}
sha: {short_sha}
focus_file: {primary_file_or_dir}
---

# Handover Note

## 1. Goal (DoD: Definition of Done, 1–2 lines)
- …

## 2. Task Summary (1–3 lines)
- …

## 3. Verification Method (criteria / expected output, 1–3 lines)
- e.g. `{path/to/artifact}` is generated, and function `{fn}` returns `{expected}`, etc.
- …

## 4. Current Status (3–5 lines, with indicators)
- 🟢 {Completed feature}: {verified behavior}
- 🟡 {In-progress feature}: {current work}
- 🔴 {Error or pending}: {problem details}

## 5. Modified Files (recent)
| Path | Note |
|---|---|
| … | … |

## 6. Next Actions (each 1 line, with optional success/fallback criteria)
- [ ] … (Success: … / If stuck: …)
- [ ] …
- [ ] …
- [ ] …
- [ ] …

## 7. Out of Scope (not part of this iteration)
- …

## 8. Unresolved / Risks (each 1 line summary)
- …

## 8.5. Failed Attempts (to prevent wasted effort)
- ❌ {Approach}: {reason for failure}

## 9. Decisions (only new ones from this session)
- …

## 10. References (paths / Issues / PRs for reopening)
- `src/...`
- Issue/PR: …

## 11. Resume Cursor (file:line/function)
- `path/to/file.ts:123` (right before function `foo`)
