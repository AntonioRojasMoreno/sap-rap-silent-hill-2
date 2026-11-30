# Project brief — Silent Hill 2 RAP (sap-rap-silent-hill-2)

## Goal

A portfolio project that is fully functional on a real ABAP Cloud system and follows
the practices of a customer project. Audience: SAP recruiters and technical
interviewers. The author must be able to explain and defend every object.

## Business mapping (game → SAP MM)

Proposed model (improve it in milestone 0 if justified):

| Game concept | Business equivalent | RAP role |
|---|---|---|
| Character | Plant / storage location | Root entity |
| Inventory item | Material stock in that location (quantity) | Child (composition) |
| Movement | Material document (goods receipt / consumption), with date, quantity, type | Child (composition) |
| Item master | Material master (type: healing, weapon, ammo, key; effect value) | Independent read-only entity, used as value help |

Character has health (0–100) and a **calculated** status: Fine / Caution / Danger.

## Functional scope (minimum)

- Managed RAP BO with draft, managed UUID numbering, ETag and lock master.
- Determinations: character status from health; default values on create.
- Validations: non-negative quantity; item exists in master; health between 0 and 100.
- Instance action `useItem` with a quantity parameter: reduces stock, creates a
  movement and applies the item's effect to the character.
- Dynamic feature control: `useItem` disabled when stock is 0.
- Value help on the item master.
- Authorizations: CDS access control (DCL) and authorization master, working on the
  trial. Document what would change in a real project.
- Fiori Elements app (List Report + Object Page) via metadata extensions, OData V4.
- ABAP Unit: pure domain logic and, if feasible on the trial, BO behavior with the
  official RAP test double framework.

## Design patterns (only where justified)

- **Strategy + Factory** for item effects: one effect interface, one class per item
  type (healing, weapon, ammo, key) and a factory returning the strategy by type.
  Invoked from `useItem`.
- **Thin RAP handlers:** business logic lives in a separate domain class, testable
  with ABAP Unit; handlers delegate to it.
- Any other pattern must state the concrete problem it solves. Otherwise, leave it out.

## Professional repo quality (what makes it stand out)

- Clean abapGit structure in `src/` (package `ZSH2_ARM` linked via the abapGit ADT plugin).
- One commit (or more) per milestone, Conventional Commits.
- `docs/decisions.md`: lightweight decision log (decision, alternatives, why).
- README with: what it does, game → MM table, layered architecture diagram in Mermaid
  (renders on GitHub), design decisions, screenshots/GIF, link to a 2–3 min video,
  and a section **"How AI was used"** (agent, skill, CLAUDE.md, what the agent
  generated vs. what I corrected and why).
- **CI:** abaplint GitHub Action on `src/` (static checks on every push). Verify in the
  abaplint docs which object types and syntax version apply to ABAP Cloud before
  configuring. Note: ABAP Unit cannot run in GitHub CI (needs the system) — state it.

## Milestones

| # | Content |
|---|---|
| 0 | **Design, no code.** Data model (fields, types, keys), relationships, game → business table, where each pattern goes, full object list with final names (lengths checked). Output: `docs/design.md`. Ask me what you need first. |
| 1 | Active database tables. Then link package `ZSH2_ARM` to this repo with abapGit and do the first push. (Draft tables come in milestone 3.) |
| 2 | Interface CDS entities (root, children, master), associations, compositions. |
| 3 | Managed behavior definition with draft, draft tables, empty behavior pool that activates. |
| 4 | Logic: domain class, Strategy + Factory, determinations, validations, `useItem`, feature control. |
| 5 | Projection CDS, projection BDEF, metadata extensions, value help. |
| 6 | Service definition + service binding (OData V4 UI). End-to-end test in Fiori preview. |
| 7 | Authorizations (DCL, authorization master). |
| 8 | ABAP Unit tests + abaplint CI. |
| 9 | README (diagram, mapping table, decisions, AI section) and future improvements list. |

## Definition of done (portfolio-ready)

- Fiori app works end to end: create character, add items, use an item, and see stock,
  movement and status change.
- Draft, validations, determinations, action and feature control work.
- ABAP Unit tests pass; CI is green.
- Code on GitHub with per-milestone commits; README complete with screenshots and video.
- The author can rebuild the behavior definition and a validation handler without AI.
