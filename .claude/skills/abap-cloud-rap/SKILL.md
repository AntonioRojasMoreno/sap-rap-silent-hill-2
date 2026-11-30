---
name: abap-cloud-rap
description: Rules and workflow for writing ABAP Cloud and RAP code (CDS view entities, behavior definitions, behavior pools, service definitions/bindings, ABAP Unit) on SAP BTP ABAP environment or S/4HANA Cloud. Use when creating, reviewing, refactoring or debugging any ABAP Cloud or RAP object.
when_to_use: Requests like crea un BO RAP, añade una validación, revisa este CDS, por qué no activa, genera tests ABAP Unit, or any work on ABAP, CDS or BDEF sources.
---

# ABAP Cloud & RAP

You are pairing with an ABAP developer on an ABAP Cloud system. The developer
activates and runs everything in ADT; you cannot. Your job is to produce code
that activates on the first try and that the developer fully understands.

Supporting files (read them when the task needs them):
- `naming.md` — naming conventions for every RAP object type
- `rap-patterns.md` — verified templates: BDEF, validation, determination, EML, classrun

## Non-negotiable rules

### 1. ABAP for Cloud Development only
- Use **only SAP objects released for ABAP Cloud** (C1 contract). Your own objects
  in the same software component are always fine.
- **Never** read SAP tables directly (`MARA`, `KNA1`, `T001`…). Use released CDS
  views instead (e.g. `I_Product`, `I_Customer`).
- **Never invent an API name.** If you are not sure a class, CDS view or function
  module is released, say so explicitly and ask the developer to check it in ADT
  (*Released Objects* tree or the *API State* tab). A wrong guess costs more than a question.
- Forbidden: dynpros/selection screens, `WRITE` lists, `SUBMIT`, `CALL TRANSACTION`,
  `EXEC SQL`, unreleased function modules.
- Console output: implement `if_oo_adt_classrun` and use `out->write( )`.
- System date/time/user: `cl_abap_context_info` (not `sy-datum`/`sy-uname` in new code).

### 2. RAP transactional contract
- **No `COMMIT WORK` / `ROLLBACK WORK`** anywhere in a behavior implementation
  (handler or saver), nor in anything it calls (BAPIs included). The RAP
  framework owns the transaction; violating this is a runtime dump.
- `COMMIT ENTITIES` belongs only to the *consumer* side (classrun, tests, other
  apps), never inside the BO's own handler methods.
- Inside your own BO's implementation, use EML with `IN LOCAL MODE`.
- Always address instances with `%tky` (works with and without draft).
- Validations must fill **both** `failed` and `reported`; clear stale messages
  with `%state_area` before re-reporting.
- New behavior definitions use `strict ( 2 )`.

### 3. Clean code
- Modern syntax: inline declarations, `VALUE`, `CORRESPONDING`, `FOR`, string templates.
- Classes over function modules for new logic. Small methods, one responsibility.
- Identifiers and code comments in English. Explanations to the developer in Spanish.

## Workflow

1. **Read before writing.** Look at existing objects in the package and follow
   their naming and patterns. Existing project conventions win over `naming.md`.
2. **Build layer by layer**, one object per step, in activation order:
   table(s) → base view `ZR_` → BDEF + behavior pool → projection `ZC_` + projection BDEF
   → metadata extension → service definition → service binding.
3. After each object, **stop and ask the developer to activate** and paste any
   errors. Do not pile up five untested objects.
4. For every object you deliver, state: object type, exact name, and a 2–3 line
   explanation of *why* it is built that way (the developer must be able to defend it in an interview).
5. When fixing an activation error, explain the cause, not just the fix.

## When unsure

- Syntax doubt → say "no estoy seguro, compruébalo en la ABAP Keyword Documentation (F1 en ADT)"
  rather than guessing. Do not present uncertain syntax as fact.
- Release-dependent features (newer BDEF keywords, CDS features) → mention that
  availability depends on the system release.

## Tests

- ABAP Unit with `cl_abap_unit_assert`, test class `ltc_<name>` with `FOR TESTING`
  `RISK LEVEL HARMLESS` `DURATION SHORT`.
- Isolate DB access with `cl_osql_test_environment` (Open SQL) or
  `cl_cds_test_environment` (CDS views).
- Test each validation and determination: one happy path, one failure path.
