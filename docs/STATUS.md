# Status

**Current milestone:** 0 — Design — **approved** on 2026-11-30. Next: milestone 1.
**Last update:** 2026-11-30 (session closed after milestone 0 approval; design committed in `ccc78ad`)

## Objects created and activated

None yet (milestone 0 is design only).

## Pending verification in the system

Check before the milestone that needs them:

| # | What | How to check | Needed in |
|---|---|---|---|
| V-1 | Internal value of the unit whose English external name is `PC` (expected `ST`) | ADT: open `I_UnitOfMeasure` (Ctrl+Shift+A), check the *API State* tab (released for ABAP Cloud), then Data Preview (F8) and find the row for piece. The exact element name of the external/commercial unit is not confirmed; it may be in a text view such as `I_UnitOfMeasureText` | Milestone 1 |
| V-2 | Data element `MEINS` is released for ABAP Cloud (C1) | ADT: open data element `MEINS`, *API State* tab. If not released → create `ZSH2_UNIT_ARM` (domain type `UNIT`, length 3, conversion routine `CUNIT`) | Milestone 1 |
| V-3 | `DDCDS_CUSTOMER_DOMAIN_VALUE_T` is released | ADT: open it, *API State* tab. If not → `CASE` in `ZR_SH2_Movement_ARM` | Milestone 2 |
| V-4 | `internal create` on association `_Movement` in the BDEF | ABAP Keyword Documentation (F1) / activation | Milestone 3 |
| V-5 | `readonly : update` fields stay editable in a new draft row until activation | Fiori preview test | Milestone 6 |
| V-6 | Exact semantics of `?=` with `aspect user`; inheritance syntax for child/projection DCL | ABAP Keyword Documentation (F1) | Milestone 7 |
| V-7 | Service binding name limit (26 chars assumed) | ADT wizard | Milestone 6 |
| V-8 | `side effects` syntax: `action useItem affects field _Character.Health ...`, `entity _Character._Movement`, `field Health affects field Status` | ABAP Keyword Documentation (F1 on `side effects`) / activation | Milestone 3 |
| V-9 | `use side effects;` in the projection BDEF, and side effect annotations visible in `$metadata` | F1 + service binding `$metadata` | Milestones 5–6 |

## Open problems

None. Open verifications V-1 to V-9 above are not problems yet; each is checked before its milestone.

## Next step

New session, milestone 1:
1. Check V-1 (internal unit for `PC` in `I_UnitOfMeasure`) and V-2 (`MEINS`
   released) in ADT and report the result. This decides whether
   `ZSH2_UNIT_ARM` is created.
2. Then: domains, data elements, the 4 tables and `ZCL_SH2_DATA_GEN_ARM`, in the
   order of `design.md` section 7, from `staging/hito-1/`.
3. Link package `ZSH2_ARM` to this repo with abapGit and do the first push.
