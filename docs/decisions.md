# Decision log

Format: decision — alternatives considered — why.

## Milestone 0 — Design (approved 2026-11-30)

**D-01 Stock changes only through goods movements.**
- Alternatives: editable quantity field on the stock row.
- Why: this is how SAP MM works (`MARD` is only changed by material documents).
  Quantity is entered once on create (posts movement 561); afterwards it is
  read-only and only `useItem` reduces it (movement 201). Every change leaves an
  audit trail.

**D-02 Real SAP movement types (561, 201) with a text view.**
- Alternatives: game labels ("Picked up", "Used").
- Why: an SAP interviewer recognizes the codes; the text view shows a readable
  label in Fiori without losing the real code.

**D-03 Movements are a composition child of Character, not of Stock.**
- Alternatives: Movement as grandchild under Stock.
- Why: the audit trail belongs to the storage location and must not depend on
  the lifecycle of a stock row. Weapons create no movement, so a stock-based
  hierarchy would not be simpler.

**D-04 `useItem` behavior per item type (Strategy + Factory).**
- Healing: consumes quantity, adds effect × quantity to health (cap 100).
  Ammo: consumes quantity. Weapon: no consumption, sets equipped weapon, no
  movement. Key: consumes 1.
- Alternatives: one `CASE` in the handler.
- Why: the types differ in three independent outcomes; Strategy keeps each type
  in one testable class and the factory keeps the only `CASE` in one place.
  "Ammo requires an equipped weapon" is deferred to future improvements.

**D-05 Thin handlers + pure domain class.**
- Alternatives: logic inside the behavior pool.
- Why: pure logic is tested with plain ABAP Unit, without RAP test doubles or DB.

**D-06 Item master is a read-only table filled by a classrun.**
- Alternatives: own RAP BO with a maintenance app.
- Why: in a real project the material master comes from S/4HANA (`I_Product`)
  and is not maintained in this app.

**D-07 DCL: `CreatedBy = aspect user` (`=`, not `?=`) + authorization master
`( instance )`.**
- Alternatives: `$session.user`; `?=`; real authorization object with IAM app.
- Why: `aspect user` is the documented DCL syntax. `?=` would also grant rows with
  empty `CreatedBy` to every user of the shared trial — fail closed with `=`.
  DCL protects reads; the authorization master protects changes. A real
  authorization object needs business roles that the trial cannot assign
  reliably; the real-project design is documented in `design.md` section 6.

**D-08 Health is a readiness KPI; status thresholds 70 / 30.**
- Alternatives: keep health without business meaning.
- Why: gives the root field a defendable business meaning and maps the status
  directly to Fiori criticality (green / yellow / red).

**D-09 Unit of measure: internal `ST`, external `PC`, copied into stock and
movement.**
- Alternatives: store `PC` directly; read the unit only from the master.
- Why: the DB stores the internal unit and the `CUNIT` conversion exit shows the
  language-dependent external one. CDS quantity semantics need the unit in the
  same entity, as in `MSEG`. Internal value and the release state of `MEINS`
  are pending verification (see `STATUS.md`).

**D-10 Naming: `_ARM` suffix always last, including draft tables
(`ZSH2_CHAR_D_ARM`).**
- Alternatives: `ZSH2_CHAR_ARM_D`.
- Why: keeps the project rule "suffix on every object" consistent; all names fit
  the 16-character table limit.

**D-11 `Status` is persisted via a determination; criticality is calculated in
the projection.**
- Alternatives: calculate `Status` with a `CASE` on `Health` in the CDS view
  (virtual, never stored).
- Why persisted:
  - The thresholds live in one place (`derive_status` in the domain class) and
    are tested with plain ABAP Unit. A CDS `CASE` would need `cl_cds_test_environment`,
    and the same rule would also be needed in ABAP for `useItem`, so it would be
    duplicated.
  - Filtering and sorting by `Status` in the List Report work on a stored column.
  - The brief asks for a determination ("character status from health").
- Accepted cost: `Status` is redundant with `Health`. It stays consistent because
  every write goes through the BO, and `setStatus` triggers on every `Health`
  change (also when `useItem` changes it).
- Criticality (`StatusCriticality`: 3 / 2 / 1) is a `CASE` on `Status` in the
  projection view `ZC_SH2_Character_ARM`: it is UI presentation only, so it is not
  stored and not in the BO layer.

**D-12 Side effects for `useItem` and for `Health`.**
- Alternatives: no side effects (user refreshes the page manually).
- Why: `useItem` runs on Stock but changes the parent (`Health`, `Status`,
  `EquippedItemID`) and creates a Movement. Without side effects Fiori only
  refreshes the returned stock row. `field Health affects field Status` covers
  the status determination in draft edit mode. The projection BDEF declares
  `use side effects`. Exact syntax marked [VERIFY] in `design.md` section 4.

**D-13 `ZCX_SH2_DOMAIN_ARM` implements `IF_ABAP_BEHV_MESSAGE` (pragmatic
compromise).**
- Alternatives: (b) RAP-free exception + mapping to RAP messages in the handlers.
- Why: the domain only raises the exception and never uses RAP behavior. It is
  still testable without the RAP runtime, and no mapping code is needed. The cost
  is a compile-time dependency on one released RAP interface. Documented in
  `design.md` 5.1 and 5.3.

**D-14 Health calculation in `INT4`, cap at 100 afterwards.**
- Alternatives: calculate directly in `INT1` fields.
- Why: `effect_value × quantity` can exceed 255 and overflow `INT1` (runtime
  error). The value is computed in `i`, capped at 100, then assigned to `INT1`.
  Covered by a unit test (50 × 6 = 300).
