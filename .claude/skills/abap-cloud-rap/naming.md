# RAP naming conventions

Based on SAP's suggested RAP naming conventions. Replace `Z` with your namespace
if the project has one. **If the package already follows another convention, keep it.**

`<Name>` = one consistent base name for the whole BO, e.g. `Mission`.

| Object | Pattern | Example |
|---|---|---|
| Database table (active) | `Z<NAME>` or `ZA_<NAME>` | `ZA_MISSION` |
| Draft table | `<active table>_D` or `ZD_<NAME>` | `ZD_MISSION` |
| CDS base / BO root view | `ZR_<Name>` | `ZR_Mission` |
| CDS interface / reuse view | `ZI_<Name>` | `ZI_Mission` |
| CDS projection (consumption) | `ZC_<Name>` | `ZC_Mission` |
| Metadata extension | same name as the projection view | `ZC_Mission` |
| Behavior definition | same name as its root view | `ZR_Mission`, `ZC_Mission` |
| Behavior pool (class) | `ZBP_<root view>` | `ZBP_R_MISSION` |
| Local handler class | `LHC_<Alias>` | `LHC_Mission` |
| Local saver class | `LSC_<root view>` | `LSC_ZR_MISSION` |
| Service definition (UI) | `ZUI_<Name>` | `ZUI_MISSION` |
| Service definition (API) | `ZAPI_<Name>` | `ZAPI_MISSION` |
| Service binding | `<service def>_O4` (OData V4) / `_O2` (V2) | `ZUI_MISSION_O4` |
| Test class (local) | `LTC_<Name>` | `LTC_VALIDATIONS` |
| Classrun / demo class | `ZCL_<Name>_DEMO` | `ZCL_MISSION_DEMO` |

Field naming:
- Table fields: `snake_case` (`mission_uuid`, `created_by`).
- CDS elements: `CamelCase` aliases (`MissionUUID`, `CreatedBy`).
- Admin fields every root needs: `CreatedBy`, `CreatedAt`, `LastChangedBy`,
  `LastChangedAt` (total etag), `LocalLastChangedAt` (etag master).
