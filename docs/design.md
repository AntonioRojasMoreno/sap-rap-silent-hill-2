# Design — Silent Hill 2 RAP (milestone 0)

Status: **approved (2026-11-30)**. The naming table in
section 7 is the single source of truth for object names. No renaming without the author's approval.

Items marked **[VERIFY]** depend on the system (release state, exact syntax) and
must be checked in ADT before the milestone that uses them. They are tracked in
`docs/STATUS.md`.

---

## 1. Business mapping (game → SAP MM)

| Game concept | SAP MM equivalent | Real SAP reference | RAP role |
|---|---|---|---|
| Character | Storage location (holds stock, consumes it) | `T001L` / `I_StorageLocation` | Root entity |
| Health (0–100) | Operational readiness KPI of the storage location | – (custom KPI) | Root field |
| Status Fine / Caution / Danger | Traffic-light KPI status | Fiori `criticality` | Root field (determination) |
| Inventory item | Material stock in a storage location | `MARD` / `I_MaterialStock` | Child (composition) |
| Movement | Material document item (goods movement) | `MSEG` / `I_MaterialDocumentItem` | Child (composition), read-only |
| Picking up an item | Initial stock entry, movement type **561** | `BWART` 561 | Created automatically |
| Using an item | Goods issue for consumption, movement type **201** | `BWART` 201 | Created by `useItem` |
| Item master | Material master (type, base unit) | `MARA` / `I_Product` | Read-only entity, value help |
| Item type (healing, weapon, ammo, key) | Material type | `MTART` | Master field |
| Equipped weapon | – (game rule, no MM equivalent) | – | Root field |

Key business rule taken from MM: **stock is never edited directly.** It only
changes through goods movements, and every change leaves a material document.

### Status thresholds

| Health | Status | Criticality (Fiori) |
|---|---|---|
| 70–100 | `FINE` | 3 (green) |
| 30–69 | `CAUTION` | 2 (yellow) |
| 0–29 | `DANGER` | 1 (red) |

`Status` is **persisted** (set by a determination that calls the domain class).
`StatusCriticality` is **not persisted**: it is a `CASE` on `Status` in the
projection view `ZC_SH2_Character_ARM`, because it is pure UI presentation.
See decision D-11.

---

## 2. Data model

Conventions for all tables:
- `client` is the first key field (`abap.clnt`).
- Transactional entities use UUID keys (`sysuuid_x16`) with managed numbering.
- Admin fields use the released `ABP_*` data elements so that the RAP managed
  runtime fills them automatically (with `@Semantics` annotations in the CDS view).
- Quantities are `abap.quan(13,3)` with a unit reference field in the same table,
  like `MSEG-MENGE` / `MSEG-MEINS`.

### 2.1 Unit of measure

- External (English, shown in Fiori): `PC`. Internal (stored in DB): `ST` (from
  German *Stück*). The conversion between both is done by conversion exit `CUNIT`.
- The base unit is stored on the item master and **copied** into stock and
  movement rows (denormalized, like `MSEG-MEINS`). Reason: CDS quantity
  semantics need the unit element in the same entity.
- Field type: data element `MEINS` (has domain `MEINS` with conversion exit
  `CUNIT`), **if it is released for ABAP Cloud** — **[VERIFY]** API State in ADT.
  Fallback: own domain `ZSH2_UNIT_ARM` (type `UNIT`, length 3, conversion routine
  `CUNIT`) and data element `ZSH2_UNIT_ARM`.
- The internal value `ST` must be confirmed in `I_UnitOfMeasure` — **[VERIFY]**,
  see `STATUS.md`. The data generator will not hard-code a wrong unit: it uses the
  value confirmed there.

### 2.2 Domains and data elements

| Name | Kind | Type | Fixed values / purpose |
|---|---|---|---|
| `ZSH2_STATUS_ARM` | Domain + data element | `CHAR 7` | `FINE`, `CAUTION`, `DANGER` |
| `ZSH2_ITEMTYPE_ARM` | Domain + data element | `CHAR 10` | `HEALING`, `WEAPON`, `AMMO`, `KEY` |
| `ZSH2_MVTYPE_ARM` | Domain + data element | `CHAR 3` | `561` Initial stock entry, `201` Consumption |
| `ZSH2_HEALTH_ARM` | Data element | `INT1` | Health 0–100 (range checked by validation) |
| `ZSH2_EFFECT_ARM` | Data element | `INT1` | Effect value of an item (health points) |
| `ZSH2_ITEMID_ARM` | Data element | `CHAR 10` | Item (material) ID |
| `ZSH2_CHARNAME_ARM` | Data element | `CHAR 40` | Character name |
| `ZSH2_ITEMDESC_ARM` | Data element | `CHAR 40` | Item description |

Status and item type use readable codes, so Fiori can show them without a text
view. Movement type uses the real MM codes, so it needs a text view (section 7).

### 2.3 `ZSH2_CHAR_ARM` — Character (root)

| Field | Key | Type / data element | Notes |
|---|---|---|---|
| `client` | X | `abap.clnt` | |
| `char_uuid` | X | `sysuuid_x16` | Managed UUID numbering |
| `character_name` | | `ZSH2_CHARNAME_ARM` | Mandatory |
| `health` | | `ZSH2_HEALTH_ARM` | Default 100 on create; validated 0–100 |
| `status` | | `ZSH2_STATUS_ARM` | Read-only, set by determination |
| `equipped_item_id` | | `ZSH2_ITEMID_ARM` | Read-only, set by `useItem` (weapon) |
| `created_by` | | `abp_creation_user` | Admin |
| `created_at` | | `abp_creation_tstmpl` | Admin |
| `last_changed_by` | | `abp_lastchange_user` | Admin |
| `last_changed_at` | | `abp_lastchange_tstmpl` | Admin, **total ETag** |
| `local_last_changed_at` | | `abp_locinst_lastchange_tstmpl` | Admin, **ETag master** |

### 2.4 `ZSH2_STOCK_ARM` — Inventory item / stock (child)

| Field | Key | Type / data element | Notes |
|---|---|---|---|
| `client` | X | `abap.clnt` | |
| `stock_uuid` | X | `sysuuid_x16` | Managed UUID numbering |
| `char_uuid` | | `sysuuid_x16` | Parent key |
| `item_id` | | `ZSH2_ITEMID_ARM` | Mandatory on create, read-only afterwards |
| `quantity` | | `abap.quan(13,3)` | Mandatory on create, read-only afterwards; ref. `base_unit` |
| `base_unit` | | `MEINS` or `ZSH2_UNIT_ARM` | Copied from item master |
| `created_by` | | `abp_creation_user` | Admin |
| `created_at` | | `abp_creation_tstmpl` | Admin |
| `local_last_changed_by` | | `abp_locinst_lastchange_user` | Admin |
| `local_last_changed_at` | | `abp_locinst_lastchange_tstmpl` | Admin, **ETag master** |

Business uniqueness: one stock row per (character, item), like `MARD`
(material + plant + storage location). Checked by validation.

### 2.5 `ZSH2_MVMT_ARM` — Movement / material document (child)

| Field | Key | Type / data element | Notes |
|---|---|---|---|
| `client` | X | `abap.clnt` | |
| `mvmt_uuid` | X | `sysuuid_x16` | Managed UUID numbering |
| `char_uuid` | | `sysuuid_x16` | Parent key |
| `item_id` | | `ZSH2_ITEMID_ARM` | |
| `movement_type` | | `ZSH2_MVTYPE_ARM` | `561` or `201` |
| `quantity` | | `abap.quan(13,3)` | Always positive; direction comes from the movement type; ref. `base_unit` |
| `base_unit` | | `MEINS` or `ZSH2_UNIT_ARM` | |
| `posting_date` | | `abap.dats` | From `cl_abap_context_info=>get_system_date( )` |
| `created_by` | | `abp_creation_user` | Admin (posting user, like `MKPF-USNAM`) |
| `created_at` | | `abp_creation_tstmpl` | Admin |
| `local_last_changed_at` | | `abp_locinst_lastchange_tstmpl` | Admin, **ETag master** |

Movements are immutable: no update, no delete, created only internally.

### 2.6 `ZSH2_ITEM_ARM` — Item master (independent, read-only)

| Field | Key | Type / data element | Notes |
|---|---|---|---|
| `client` | X | `abap.clnt` | |
| `item_id` | X | `ZSH2_ITEMID_ARM` | Semantic key, e.g. `HDRINK` |
| `item_type` | | `ZSH2_ITEMTYPE_ARM` | Selects the effect strategy |
| `description` | | `ZSH2_ITEMDESC_ARM` | Single language (EN); a text table like `MAKT` is a future improvement |
| `effect_value` | | `ZSH2_EFFECT_ARM` | Health points restored (only `HEALING` uses it) |
| `base_unit` | | `MEINS` or `ZSH2_UNIT_ARM` | |

No admin fields: the master is not a RAP BO, it is not maintained in this app and
it is filled only by the data generator class. In a real project it would be
`I_Product` from S/4HANA.

### 2.7 Draft tables

The whole composition tree must be draft-enabled, so each child has a draft
table even if it is read-only in the UI: `ZSH2_CHAR_D_ARM`, `ZSH2_STOCK_D_ARM`,
`ZSH2_MVMT_D_ARM`. They are generated by ADT from the behavior definition in
milestone 3 (quick fix), not designed by hand.

---

## 3. Relationships and cardinalities

```mermaid
erDiagram
    CHARACTER ||--o{ STOCK : "composition _Stock [0..*]"
    CHARACTER ||--o{ MOVEMENT : "composition _Movement [0..*]"
    STOCK }o--|| ITEM : "association _Item [1..1]"
    MOVEMENT }o--|| ITEM : "association _Item [1..1]"
    CHARACTER }o--o| ITEM : "association _EquippedItem [0..1]"
    MOVEMENT }o--o| MVMT_TYPE_TEXT : "association _MovementTypeText [0..1]"
```

| From | To | Kind | Cardinality | Why |
|---|---|---|---|---|
| Character | Stock | Composition `_Stock` | `[0..*]` | Stock belongs to the storage location; lifecycle tied to parent |
| Character | Movement | Composition `_Movement` | `[0..*]` | Movements are an audit trail of the location. Not under Stock, so that the audit trail does not depend on a stock row |
| Stock / Movement | Character | To-parent `_Character` | `[1..1]` | Required by RAP for lock/ETag/auth dependency |
| Stock / Movement | Item | Association `_Item` | `[1..1]` | Description, type and unit for display and value help |
| Character | Item | Association `_EquippedItem` | `[0..1]` | Description of the equipped weapon |
| Movement | Movement type text | Association `_MovementTypeText` | `[0..1]` | Text for codes `561` / `201` |

---

## 4. Behavior (milestones 3–4)

### Character (root)
- `managed`, `strict ( 2 )`, `with draft`, managed UUID numbering.
- `lock master`, `total etag LastChangedAt`, `etag master LocalLastChangedAt`.
- `authorization master ( instance )`.
- `create`, `update`, `delete`; `_Stock { create; with draft; }`;
  `_Movement { internal create; with draft; }` — only the BO itself creates
  movements. **[VERIFY]** `internal create` on an association in milestone 3.
- Read-only fields: `Status`, `EquippedItemID`, admin fields.
- Determinations: `setDefaults` on modify `{ create; }` → `Health = 100`;
  `setStatus` on modify `{ create; field Health; }` → status from health via the
  domain class.
- Validation: `validateHealth` on save `{ create; field Health; }` → 0–100.
- Side effect: `field Health affects field Status` — `setStatus` runs on modify,
  so in draft edit mode Fiori must reload `Status` after the user changes
  `Health`.

### Stock (child)
- `lock dependent`, `authorization dependent`, `etag master LocalLastChangedAt`.
- `update`; **no delete** (in MM you do not delete stock, you post a movement).
- `ItemID`, `Quantity`: `mandatory : create`, `readonly : update`.
  **[VERIFY]** in milestone 6 that a new draft row stays editable until activation.
- `BaseUnit` read-only.
- Determinations: `setBaseUnit` on modify `{ create; field ItemID; }` (copied
  from master); `postInitialEntry` on save `{ create; }` → creates movement 561.
- Validations: `validateItem` (exists in master), `validateQuantity` (> 0 on
  create, never negative), `validateUniqueItem` (one row per character and item).
- Action: `useItem` with parameter `ZD_SH2_UseItemParam_ARM` (`Quantity : abap.int4`),
  `features : instance` → disabled when `Quantity = 0`.
- Side effects for `useItem`: the action runs on Stock but also changes the parent
  (`Health`, `Status`, `EquippedItemID`) and creates a sibling `Movement`. Without
  side effects Fiori only refreshes the stock row returned as `$self`, and the
  header and movement table stay stale until a manual refresh. Intended syntax
  (**[VERIFY]** in milestone 3: target paths through `_Character`, and whether
  `entity` is the right target for the movement list):
  ```
  side effects
  {
    action useItem affects field Quantity,
                           field _Character.Health,
                           field _Character.Status,
                           field _Character.EquippedItemID,
                           entity _Character._Movement;
  }
  ```
  The Character side effect (`field Health affects field Status`) goes in the
  same `side effects` block of the Character entity.
- Projection BDEF `ZC_SH2_Character_ARM` (milestone 5): `use side effects;` so the
  side effects reach the OData V4 metadata. **[VERIFY]** syntax and that the
  annotations appear in `$metadata` in milestone 6.

### Movement (child)
- `lock dependent`, `authorization dependent`, `etag master LocalLastChangedAt`.
- No create/update/delete from outside. All fields read-only.

### `useItem` per item type (Strategy)

| Item type | Stock consumed | Health | Equipped weapon | Movement |
|---|---|---|---|---|
| `HEALING` | requested quantity | + `effect_value` × quantity, capped at 100 | – | 201 |
| `AMMO` | requested quantity | – | – | 201 |
| `WEAPON` | none | – | set to this item | none (no stock change, so no material document) |
| `KEY` | always 1 (parameter ignored) | – | – | 201 |

Common rules (domain class, not strategies): requested quantity > 0; consumed
quantity ≤ stock; new status derived from new health.

**Overflow rule:** `health` and `effect_value` are `INT1` (0–255), so
`effect_value × quantity` can exceed 255 (for example 50 × 6 = 300). The heal
strategy and the domain class compute in `INT4` (type `i`): new health =
`health + effect_value × quantity` in `i`, then capped at 100, and only then
assigned to the `INT1` field. The cap is never applied after an `INT1`
assignment.

### Key unit test cases (milestone 8)

| Class | Case | Expected |
|---|---|---|
| Domain | `derive_status` at 100 / 70 / 69 / 30 / 29 / 0 | FINE / FINE / CAUTION / CAUTION / DANGER / DANGER |
| Heal strategy + domain | health 20, effect 50, quantity 6 (product 300 > 255) | health 100, no overflow exception |
| Heal strategy + domain | health 20, effect 25, quantity 2 | health 70, status FINE |
| Domain | requested quantity > stock | `ZCX_SH2_DOMAIN_ARM` (not enough stock) |
| Domain | requested quantity 0 | `ZCX_SH2_DOMAIN_ARM` (invalid quantity) |
| Weapon strategy | any quantity | consumed 0, equipped item set, no movement |
| Key strategy | quantity 5 | consumed 1 |
| Factory | unknown item type | `ZCX_SH2_DOMAIN_ARM` |

---

## 5. Design patterns

### 5.1 Thin RAP handlers + separate domain class

- **Where:** `ZCL_SH2_CHARACTER_DOMAIN_ARM`. Handlers in `ZBP_R_SH2_CHARACTER_ARM`
  only read with EML, call the domain class, and write back with EML.
- **Problem it solves:** handler methods can only be tested through the RAP
  runtime (EML, test doubles, buffers). Status rules and the `useItem` calculation
  are pure logic; in a plain class they are tested with plain ABAP Unit — fast, no
  DB, no framework. It also keeps the business rules in one place, so a future API
  or background job can reuse them.
- **Contract:** the domain class has no EML, no SQL and no RAP derived types
  (`TYPE TABLE FOR ...`, `%tky`). Input and output are plain structures. Errors
  are raised as `ZCX_SH2_DOMAIN_ARM`.
- **Accepted exception to the contract:** `ZCX_SH2_DOMAIN_ARM` implements
  `IF_ABAP_BEHV_MESSAGE`, which is a RAP interface (see 5.3). This is a
  deliberate, pragmatic compromise: the domain only *raises* it and never uses
  any RAP behavior. It still runs and is tested without the RAP runtime. The
  price is a compile-time dependency on one released RAP interface. If the domain
  had to be reused outside RAP, the fix would be a RAP-free exception plus a
  mapping in the handler.

### 5.2 Strategy + Factory for item effects

- **Where:** interface `ZIF_SH2_ITEM_EFFECT_ARM` (method `apply`), one class per
  item type (`ZCL_SH2_EFFECT_HEAL_ARM`, `_WEAPON_`, `_AMMO_`, `_KEY_`), and
  `ZCL_SH2_EFFECT_FACTORY_ARM=>get_effect( item_type )`. Called by the domain
  class from `use_item`, which is called by the `useItem` handler.
- **Problem it solves:** the four types differ in three independent things
  (consumed quantity, health change, equipped weapon). Without Strategy this is a
  `CASE` repeated in each of those decisions. With Strategy, adding a type (for
  example "Ammo requires equipped weapon") means one new or changed class, and
  each class is tested alone.
- **Why a factory:** the `CASE item_type` exists exactly once. An unknown type
  raises `ZCX_SH2_DOMAIN_ARM` in one place.

### 5.3 Exception class usable as RAP message

- **Where:** `ZCX_SH2_DOMAIN_ARM` implements `IF_ABAP_BEHV_MESSAGE`, texts in
  message class `ZSH2_MSG_ARM`.
- **Problem it solves:** the same error (for example "not enough stock") is raised
  by the domain class and shown in Fiori without mapping code; texts are
  translatable and not hard-coded strings.
- **Trade-off (same as in 5.1):** this couples the domain to one RAP interface.
  Accepted because the alternative (a RAP-free exception + mapping code in every
  handler that calls the domain) adds code with no benefit in this project. The
  domain still has no EML, SQL or RAP derived types.

Patterns intentionally **not** used: repository/DAO layer (RAP managed already
is the persistence layer), dependency injection framework (the factory is
enough), saver class (managed save is enough).

---

## 6. Authorizations (milestone 7)

### On the trial
- **Read (DCL):** each user sees only the characters they created.
  ```
  grant select on ZR_SH2_Character_ARM where CreatedBy = aspect user;
  ```
  Children and projections use `inheriting conditions` from their parent / base
  entity. **[VERIFY]** exact inheritance syntax in milestone 7.
- **`=` and not `?=`:** `?=` also makes the condition true when the element is
  initial or null. `CreatedBy` is always filled by the managed runtime, so an
  empty value would only come from inconsistent data (for example rows inserted
  by SQL). With `?=` those rows would be visible to **every** user of the shared
  trial; with `=` they are visible to nobody. Fail closed. **[VERIFY]** the exact
  `?=` semantics in the ABAP Keyword Documentation (F1 on `aspect user`).
- **Modify (authorization master `instance`):** only the creator may update,
  delete or run `useItem` (checked on the root; children are `authorization
  dependent`). DCL protects reads; the authorization master protects
  modifications — two different layers.

### In a real project
- Authorization object `ZSH2_WERKS` (max 10 chars) with fields `ACTVT` and
  plant / storage location, checked with `AUTHORITY-CHECK` in the authorization
  master and with `aspect pfcg_auth` in the DCL.
- IAM app + business catalog + business role assigned by the administrator.
- `authorization master ( global, instance )` so that create is also checked.
- Not built here: the shared trial does not allow assigning our own business
  roles reliably.

---

## 7. Object names (single source of truth)

Limits: DB tables 16, CDS entities 30, classes/interfaces 30, data
elements/domains 30, message class 20, service binding 26. Lengths checked with a script.

| # | Milestone | Object | Type | Length / limit |
|---|---|---|---|---|
| 1 | 1 | `ZSH2_STATUS_ARM` | Domain + data element | 15 / 30 |
| 2 | 1 | `ZSH2_ITEMTYPE_ARM` | Domain + data element | 17 / 30 |
| 3 | 1 | `ZSH2_MVTYPE_ARM` | Domain + data element | 15 / 30 |
| 4 | 1 | `ZSH2_HEALTH_ARM` | Data element | 15 / 30 |
| 5 | 1 | `ZSH2_EFFECT_ARM` | Data element | 15 / 30 |
| 6 | 1 | `ZSH2_ITEMID_ARM` | Data element | 15 / 30 |
| 7 | 1 | `ZSH2_CHARNAME_ARM` | Data element | 17 / 30 |
| 8 | 1 | `ZSH2_ITEMDESC_ARM` | Data element | 17 / 30 |
| 9 | 1 | `ZSH2_UNIT_ARM` | Domain + data element (**only if `MEINS` is not released**) | 13 / 30 |
| 10 | 1 | `ZSH2_ITEM_ARM` | DB table (item master) | 13 / 16 |
| 11 | 1 | `ZSH2_CHAR_ARM` | DB table (character) | 13 / 16 |
| 12 | 1 | `ZSH2_STOCK_ARM` | DB table (stock) | 14 / 16 |
| 13 | 1 | `ZSH2_MVMT_ARM` | DB table (movement) | 13 / 16 |
| 14 | 1 | `ZCL_SH2_DATA_GEN_ARM` | Class (`IF_OO_ADT_CLASSRUN`, fills item master) | 20 / 30 |
| 15 | 2 | `ZI_SH2_Item_ARM` | CDS view entity (item master, value help) | 15 / 30 |
| 16 | 2 | `ZI_SH2_MvmtTypeText_ARM` | CDS view entity (domain fixed value texts) | 23 / 30 |
| 17 | 2 | `ZR_SH2_Character_ARM` | CDS root view entity | 20 / 30 |
| 18 | 2 | `ZR_SH2_Stock_ARM` | CDS view entity (child) | 16 / 30 |
| 19 | 2 | `ZR_SH2_Movement_ARM` | CDS view entity (child) | 19 / 30 |
| 20 | 3 | `ZR_SH2_Character_ARM` | Behavior definition (managed, draft) | 20 / 30 |
| 21 | 3 | `ZSH2_CHAR_D_ARM` | Draft table | 15 / 16 |
| 22 | 3 | `ZSH2_STOCK_D_ARM` | Draft table | 16 / 16 |
| 23 | 3 | `ZSH2_MVMT_D_ARM` | Draft table | 15 / 16 |
| 24 | 3 | `ZBP_R_SH2_CHARACTER_ARM` | Behavior pool (class) | 23 / 30 |
| 25 | 4 | `ZSH2_MSG_ARM` | Message class | 12 / 20 |
| 26 | 4 | `ZCX_SH2_DOMAIN_ARM` | Exception class | 18 / 30 |
| 27 | 4 | `ZIF_SH2_ITEM_EFFECT_ARM` | Interface (strategy) | 23 / 30 |
| 28 | 4 | `ZCL_SH2_EFFECT_HEAL_ARM` | Class (strategy) | 23 / 30 |
| 29 | 4 | `ZCL_SH2_EFFECT_WEAPON_ARM` | Class (strategy) | 25 / 30 |
| 30 | 4 | `ZCL_SH2_EFFECT_AMMO_ARM` | Class (strategy) | 23 / 30 |
| 31 | 4 | `ZCL_SH2_EFFECT_KEY_ARM` | Class (strategy) | 22 / 30 |
| 32 | 4 | `ZCL_SH2_EFFECT_FACTORY_ARM` | Class (factory) | 26 / 30 |
| 33 | 4 | `ZCL_SH2_CHARACTER_DOMAIN_ARM` | Class (domain logic) | 28 / 30 |
| 34 | 4 | `ZD_SH2_UseItemParam_ARM` | CDS abstract entity (action parameter) | 23 / 30 |
| 35 | 5 | `ZC_SH2_Character_ARM` | CDS projection view (root) | 20 / 30 |
| 36 | 5 | `ZC_SH2_Stock_ARM` | CDS projection view | 16 / 30 |
| 37 | 5 | `ZC_SH2_Movement_ARM` | CDS projection view | 19 / 30 |
| 38 | 5 | `ZC_SH2_Character_ARM` | Behavior definition (projection) | 20 / 30 |
| 39 | 5 | `ZC_SH2_Character_ARM` | Metadata extension | 20 / 30 |
| 40 | 5 | `ZC_SH2_Stock_ARM` | Metadata extension | 16 / 30 |
| 41 | 5 | `ZC_SH2_Movement_ARM` | Metadata extension | 19 / 30 |
| 42 | 6 | `ZUI_SH2_CHARACTER_ARM` | Service definition | 21 / 30 |
| 43 | 6 | `ZUI_SH2_CHARACTER_O4_ARM` | Service binding (OData V4 – UI) | 24 / 26 |
| 44 | 7 | `ZR_SH2_CHARACTER_ARM` | Access control (DCL) | 20 / 30 |
| 45 | 7 | `ZR_SH2_STOCK_ARM` | Access control (DCL) | 16 / 30 |
| 46 | 7 | `ZR_SH2_MOVEMENT_ARM` | Access control (DCL) | 19 / 30 |
| 47 | 7 | `ZC_SH2_CHARACTER_ARM` | Access control (DCL) | 20 / 30 |
| 48 | 7 | `ZC_SH2_STOCK_ARM` | Access control (DCL) | 16 / 30 |
| 49 | 7 | `ZC_SH2_MOVEMENT_ARM` | Access control (DCL) | 19 / 30 |
| 50 | 8 | `ZTC_SH2_CHARACTER_BO_ARM` | Global test class (RAP BO test doubles) | 24 / 30 |
| 51 | 8 | `.abaplint.json`, `.github/workflows/abaplint.yml` | Repo files (not ABAP objects) | – |

Not separate repository objects (they live in class includes):
- Local handler classes `LHC_CHARACTER`, `LHC_STOCK` in the behavior pool.
- Local test classes `LTC_DOMAIN`, `LTC_FACTORY` and one `LTC_<TYPE>` per
  strategy, in the test includes of their global classes (milestone 8).

Remarks:
- The behavior definition, projection, metadata extension and DCL objects share
  the name of the CDS entity they belong to (SAP convention).
- The `_ARM` suffix is always last, including draft tables (`_D_ARM`), to
  keep the "suffix on every object" rule.
- `ZD_` prefix for the abstract entity follows the SAP VDM convention (`D_` =
  abstract entity / action parameter).
- `ZI_SH2_MvmtTypeText_ARM` reads `DDCDS_CUSTOMER_DOMAIN_VALUE_T` —
  **[VERIFY]** it is released on the trial. Fallback: `CASE` in the movement view.
- Service binding limit of 26 characters — **[VERIFY]** in the ADT wizard.

---

## 8. Layered architecture

```mermaid
flowchart TB
    UI["Fiori Elements app<br/>List Report + Object Page"]
    subgraph Service["Service layer"]
        SRVB["ZUI_SH2_CHARACTER_O4_ARM<br/>service binding OData V4"]
        SRVD["ZUI_SH2_CHARACTER_ARM<br/>service definition"]
    end
    subgraph Projection["Projection layer (UI-specific)"]
        CPROJ["ZC_SH2_* projection views<br/>+ metadata extensions"]
        CBDEF["ZC_SH2_Character_ARM<br/>projection BDEF"]
    end
    subgraph BO["Business object layer"]
        RVIEW["ZR_SH2_* view entities"]
        RBDEF["ZR_SH2_Character_ARM<br/>BDEF managed + draft"]
        BP["ZBP_R_SH2_CHARACTER_ARM<br/>thin handlers"]
    end
    subgraph Domain["Domain layer (pure ABAP, unit-tested)"]
        DOM["ZCL_SH2_CHARACTER_DOMAIN_ARM"]
        FAC["ZCL_SH2_EFFECT_FACTORY_ARM"]
        STR["ZIF_SH2_ITEM_EFFECT_ARM<br/>HEAL / WEAPON / AMMO / KEY"]
    end
    subgraph Data["Persistence"]
        TAB["ZSH2_CHAR / STOCK / MVMT _ARM<br/>+ draft tables"]
        MASTER["ZSH2_ITEM_ARM<br/>via ZI_SH2_Item_ARM"]
    end
    DCL["DCL roles<br/>CreatedBy = aspect user"]

    UI --> SRVB --> SRVD --> CPROJ
    CPROJ --> CBDEF --> RBDEF
    CPROJ --> RVIEW
    RBDEF --> BP
    BP --> DOM --> FAC --> STR
    RVIEW --> TAB
    RVIEW --> MASTER
    DCL -.-> RVIEW
    DCL -.-> CPROJ
```

---

## 9. Future improvements (out of scope)

- `AMMO` requires an equipped weapon (new rule in the ammo strategy).
- Item text table per language (like `MAKT`).
- Semantic business key for the character (storage location code) with uniqueness check.
- Additional movement types: 101 goods receipt, 311 transfer between characters.
- Real authorization object, IAM app and business catalog (see section 6).
- Delete stock rows only when quantity is 0.
