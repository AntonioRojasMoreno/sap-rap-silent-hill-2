# Silent Hill 2 RAP — agent instructions

Portfolio project: a RAP application in ABAP Cloud whose Silent Hill 2 theme maps
to a real business process (simplified SAP MM: stock and goods movements).
**Full scope, model and milestones: `docs/PROJECT_BRIEF.md`. Read it at the start of every session.**

## System

- SAP BTP, ABAP environment (trial). IDE: Eclipse + ADT. ABAP for Cloud Development only.
- Package: `ZSH2_ARM`.
- Naming: prefix `Z`, suffix `_ARM` on every object (my initials; the trial is a
  shared system, so the suffix prevents name clashes). Max lengths: DB tables 16,
  CDS entities 30, classes 30. Always apply the `abap-cloud-rap` skill.
- Once milestone 0 is approved, the naming table in `docs/design.md` is the single
  source of truth. Never rename an object after that without asking me.

## Repository layout

| Path | Owner | Rule |
|---|---|---|
| `src/` | **abapGit** | Never create or edit files here. It is written only by abapGit push from the system. Read it to see the real activated state. |
| `staging/hito-N/` | you | Source code for me to paste into ADT. One file per object, named `<OBJECT_NAME>.<type>.txt`, plus `00_ORDER.md` with creation order and ADT steps. Git-ignored. |
| `docs/` | you + me | `design.md`, `decisions.md`, `STATUS.md`, diagrams. |
| `README.md` | you | Written in milestone 9. |

## How we work

- **One milestone per session.** Never start milestone N+1 until I write
  "OK, hito N activado y probado".
- Milestone deliverable format (in `staging/hito-N/00_ORDER.md` plus the reply):
  1. Goal in 2 lines.
  2. Objects in creation/activation order.
  3. Per object: type, name, exact ADT steps (which right-click, which wizard),
     and the **complete** source in its staging file. Never fragments or "rest unchanged".
  4. How to test the milestone.
  5. "Decisions" block: 3–5 bullets, each decision with its why.
  6. Proposed commit message (Conventional Commits, English).
- When I paste an activation error: explain the cause in 2 lines, then rewrite the
  **whole** corrected staging file.
- When I confirm a milestone: append its decisions to `docs/decisions.md` and
  update `docs/STATUS.md`. Then, without asking, commit and push to `origin/main`
  with the commit message proposed for that milestone. Only the files you own
  (`docs/`, `README.md`) and abapGit changes already in `src/`; never `staging/`.
  If the push fails, report the error and do not force-push.
- **End of session:** when I say "cerramos", update `docs/STATUS.md` with current
  milestone, objects created and activated (name + type), open problems and the exact
  next step. Then, without asking, commit only `docs/STATUS.md` with message
  `docs: update status at session close` and push to `origin/main` (same push
  rules as milestone approval). Next session starts by reading it.

## Rules

- Never claim code activates or works: you cannot run it. Say what I must check.
- If unsure about a syntax or whether something is released for ABAP Cloud, say so
  and tell me where to check (ABAP Keyword Documentation, ADT API State). Never invent.
- No over-engineering: every pattern must solve a concrete problem you can name.
- Talk to me in Spanish, briefly. Everything that goes into the repo (code, comments,
  docs, README, commit messages) in English.
